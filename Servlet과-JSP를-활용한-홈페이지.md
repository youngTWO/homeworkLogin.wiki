
## 1. 홈페이지 설명  
회원가입가 로그인 기능을 가진 간단한 홈페이지입니다. 회원가입시 ID, PW, 이름 등의 정보를 입력하여 가입하지만 이미 등록되어있는 ID라면 회원가입에 실패합니다. 로그인시에는 등록 되어있는 ID와 PW가 전부 일치해야합니다.

##2. 구현
  1. **메인 페이지** (index.jsp)  
    회원 가입과 로그인 페이지를 선택할 수 있다. 각각 loginForm.jsp와 registerForm.jsp로 이동한다.

  2. **회원 가입 페이지**  
    회원 가입시 아이디, 비밀번호, 이름, 성별, 이메일을 입력하여 register 버튼을 누른다. 입력된 값들은 POST method로 DoRegister.java 파일로 보내져 Customer 객체로 저장된다. 하지만 이미 가입되어있는 아이디라면 회원가입에 실패한다.  

    중복되지 않은 아이디를 사용하여 회원가입에 성공하는 경우, Doregister.java에서 form data(아이디, 비밀번호 등)를 RequestDispatcher 객체를 통해 registerSuccess.jsp에 보여준다.

    *[DoRegister.java 의 doPost 함수 일부]*
    ~~~~
		if(service.findCustomer(customerId) == null) {
			service.addCustomer(customer);
			page = "/view/registerSuccess.jsp";
			
			request.setAttribute("customer", customer);
		}
		else {
			page = "/view/registerFail.jsp";
		}
		
		RequestDispatcher dispatcher = request.getRequestDispatcher(page);
		dispatcher.forward(request, response);
    ~~~~  


  3. **로그인 페이지**  
    index.jsp를 통해 loginForm.jsp로 들어온다. 아이디와 비밀번호를 입력하고 login 버튼을 누르면 입력된 데이터를 DoLogin.java로 보내 CustomerService의 login 함수를 통해 가입된 회원인지, 올바른 비밀번호를 입력했는지를 확인한다.  

    만약, 아이디와 비밀번호 둘 중 하나라도 잘못된 데이터라면(login 함수가 null을 return), loginFail.jsp로 실패를 일린다. 성공시에는 loginSuccess.jsp로 아이디와 함께 로그인 성공을 알린다.  

    *[DoLogin.java 의 doPost 함수 일부]*
    ~~~~
		CustomerService service = (CustomerService) CustomerService.getInstance();
		Customer customer = service.login(id, password);
		
		String page;
		
		if(customer == null) {
			page = "/view/loginFail.jsp";
			request.setAttribute("id", id);
		}
		else {
			page = "/view/loginSuccess.jsp";
			request.setAttribute("customer", customer);
		}
		
		RequestDispatcher dispatcher = request.getRequestDispatcher(page);
		dispatcher.forward(request, response);
    ~~~~  


##3. 구현환경
  환경 : Windows10, Java1.8, Spring4.2.5, Tomcat8.0  
  도구 : Eclipse