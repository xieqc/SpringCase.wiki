Welcome to the SpringCase wiki!
https://www.activiti.org/userguide/#download
'com.h2database:h2:1.4.199',
            'de.odysseus.juel:juel-api:2.2.7',
            'de.odysseus.juel:juel-impl:2.2.7',
            'de.odysseus.juel:juel-spi:2.2.7',
            'org.activiti:activiti-engine:6.0.0',
            'org.activiti:activiti-spring:6.0.0',
            'org.activiti:activiti-rest:6.0.0',
            'org.activiti:activiti-common-rest:6.0.0',
            'org.activiti:activiti-form-api:6.0.0',
            'org.activiti:activiti-dmn-api:6.0.0',
            'org.activiti:activiti-image-generator:6.0.0',
            'org.activiti:activiti-process-validation:6.0.0',
            'org.activiti:activiti-bpmn-model:6.0.0',
            'org.activiti:activiti-bpmn-converter:6.0.0',

@Test
	public void ActivitiTest() {
		/* 方式一：javaConfig
		ProcessEngineConfiguration processEngineConfiguration = SpringProcessEngineConfiguration.createStandaloneProcessEngineConfiguration();
		processEngineConfiguration.setJdbcDriver("com.mysql.jdbc.Driver");
		processEngineConfiguration.setJdbcUrl("jdbc:mysql://localhost:3306/activiti_db?characterEncoding=UTF-8");
		processEngineConfiguration.setJdbcUsername("root");
		processEngineConfiguration.setJdbcPassword("123");
		processEngineConfiguration.setDatabaseSchemaUpdate(ProcessEngineConfiguration.DB_SCHEMA_UPDATE_TRUE);
		ProcessEngine processEngine = processEngineConfiguration.buildProcessEngine();
		RepositoryService repositoryService = processEngine.getRepositoryService();
		repositoryService.createDeployment().addClasspathResource("case-bpmn20.xml").deploy();
		ProcessInstance processInstance = processEngine.getRuntimeService().startProcessInstanceByKey("myCaseKey1");
		processEngine.close(); */
		/* 方式二：springXML */
		RuntimeService runtimeService = processEngine.getRuntimeService();
		TaskService taskService = processEngine.getTaskService();
		IdentityService identityService = processEngine.getIdentityService();
		/* step1:请假
		//启动流程实例，key是BPMN模型文件里process元素的id
		ProcessInstance processInstance = runtimeService.startProcessInstanceByKey("myCaseKey1");
		//流程实例启动后，流程会跳转到请假申请节点
		Task vacationApply = taskService.createTaskQuery().processInstanceId(processInstance.getId()).singleResult();
		//设置请假申请任务的执行人
		taskService.setAssignee(vacationApply.getId(), "employee12");
		//设置流程参数：请假天数和表单ID(formId是用来将流程数据和表单数据关联起来)
		Map<String, Object> args = new HashMap<>();
		args.put("day", 2);
		args.put("formId", "1");
		//完成请假申请任务
		taskService.complete(vacationApply.getId(), args); */
		/* step2: 审批列表*/
		//查出当前登录用户所在的用户组
		String userName = "wangwu"; // "zhangsan","lisi","wangwu"
		List<Group> groups = identityService.createGroupQuery().groupMember(userName).list();
		List<String> groupNames = groups.stream().map(group -> group.getName()).collect(Collectors.toList());
		//查询用户组的待审批请假流程列表
		Integer pageNum = 1; Integer pageSize = 10;
		List<Task> tasks = taskService.createTaskQuery().processDefinitionKey("myCaseKey1").taskCandidateGroupIn(groupNames).listPage(pageNum - 1, pageSize);
		//根据流程实例ID查询请假申请表单数据
		List<String> processInstanceIds = tasks.stream().map(task -> task.getProcessInstanceId()).collect(Collectors.toList());
		//List<VacationApplyBasicPO> vacationApplyList = vacationRepository.getVacationApplyList(processInstanceIds);
		/* step3: 审批 */
		//查询当前审批节点
		Task vacationAudit = taskService.createTaskQuery().taskId(tasks.get(0).getId()).singleResult();
		Boolean flag = true;
		if (flag) {//审批通过
			//设置流程参数：审批ID
			Map<String, Object> args = new HashMap<>();
			args.put("auditId", "1");
			//设置审批任务的执行人
			taskService.claim(vacationAudit.getId(), userName);
			//完成审批任务
			taskService.complete(vacationAudit.getId(), args);
		} else {
			//审批不通过，结束流程
			runtimeService.deleteProcessInstance(vacationAudit.getProcessInstanceId(), "1");
		}
		processEngine.close();
		System.out.println("123");
	}

	@Test
	public void ActivitiShow() {
		String processInstanceId = "22501";
		RuntimeService runtimeService = processEngine.getRuntimeService();
		TaskService taskService = processEngine.getTaskService();
		IdentityService identityService = processEngine.getIdentityService();
		HistoryService historyService = processEngine.getHistoryService();
		RepositoryService repositoryService = processEngine.getRepositoryService();
		//获得流程实例
		ProcessInstance processInstance = runtimeService.createProcessInstanceQuery().processInstanceId(processInstanceId).singleResult();
		String processDefinitionId = StringUtils.EMPTY;
		if (processInstance == null) {
			//查询已经结束的流程实例
			HistoricProcessInstance processInstanceHistory = historyService.createHistoricProcessInstanceQuery().processInstanceId(processInstanceId).singleResult();
			if (processInstanceHistory != null)
				processDefinitionId = processInstanceHistory.getProcessDefinitionId();
		} else {
			processDefinitionId = processInstance.getProcessDefinitionId();
		}
		//使用宋体
		String fontName = "宋体";
		//获取BPMN模型对象
		BpmnModel model = repositoryService.getBpmnModel(processDefinitionId);
		//获取流程实例当前的节点，需要高亮显示
		List<String> currentActs = Collections.EMPTY_LIST;
		if (processInstance != null)
			currentActs = runtimeService.getActiveActivityIds(processInstance.getId());

		try {
			InputStream is = processEngine.getProcessEngineConfiguration().getProcessDiagramGenerator().generateDiagram(model, "png", currentActs, new ArrayList<String>(),
							fontName, fontName, fontName, null, 1.0);
			if (is == null)
				return;
			BufferedImage image = ImageIO.read(is);
			BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream(new File("C:\\test.jpg")));
			ImageIO.write(image, "png", out);
			is.close();
			out.close();
		} catch (Exception ex) {
			ex.printStackTrace();
		}
	}