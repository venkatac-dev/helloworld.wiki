### Welcome to the helloworld wiki!

Download titanic_float_none.zip from the below link
https://drive.google.com/file/d/1VqGXbSGtO9SG68GtxZfmAJoKKwKideqk/view?usp=sharing

Team will meet twice weekly on
1. Monday at 1:45 PM: to discuss what to achieve in the week
2. Friday at 10:00 AM: to discuss what has been achieved in the week and challenges faced

[Sprint Backlog](https://docs.google.com/spreadsheets/d/1raR5K20SubNN3jVZILlJESk2jnIMaX9GT8kE13hrUd0/edit?usp=sharing)

#### Iteration 1 (10/02/2017 - 10/15/2017) Plan:

###### a. Goal: Create login/registration screen for users and authenticate user access

Use Case 1: As a new user to the application, I want to register for the application access by filling out  the form provided on mobile screen with required information such as Phone number, Display name and Display image and by agreeing to the terms and conditions of the application. Any errors or disagreeing with the terms and conditions should return the user to the first registration screen with appropriate error message and suggestion.

Tasks:
1. Create login/registration interface using HTML5, CSS and Mobile jQuery
2. Build database tables (Couchbase buckets) for storing user details
3. Build services in JavaScript that map UI to database for updating and
authenticating application access to users
4. Code review and refactoring
5. Defect fixes

Use Case 2: As a registered user, I would be able to login to the application. Also, I should be provided with an option to logout of the application.

Tasks:
1. Research and Install Unit test framework into the code base
2. Test login screen by creating dummy users and make sure that everything works as expected
3. Report any issues/bugs that my raise and test again after fixing issues
4. Code review and refactoring
5. Defect fixes

Task/Work Distribution:
Akila Santhoshi Vegesna: Use Case 1 (Task 1)
Venkata Chakradhar Reddy Challa: Use Case 1 (Task 2, 3, 4 & 5), Use Case 2 (Task 1, 4 & 5) 
Ashish Kumar Mekala: Use Case 2 (Task 2 & Task 3)
Additional Task (for whole team): Document work process and integrate it with other team member’s documentation.


Tasks pushed to next Iteration (2):
1. An option to logout of the application development.
2. Test cases are not implemented properly and needs code changes. Full test coverage is not done.

###### Take Away from Iteration 1:

What done well:
1. Team is active and engaged in work
2. Progressive and able to provide in-time deliveries
3. Able to work independently and as a team

To consider:
1. Team needs to focus on improving technical skills
2. Pro-activeness to bug-fixing needs to improved


#### Iteration 2 (10/16/2017 - 10/29/2017) Plan:

###### a. Goal: Finish moved tasks from Iteration 1

Use Case 1: As a user, I should be provided with an option to logout of the application.

Tasks:
1. Implement an option to logout of the application

Use Case 2:  Implement remaining Unit test cases for login page (Including the functionalities developed in this iteration). Provide full test coverage.

Tasks:
1. Implementing Unit test cases
2. Code review/ refactoring

###### b. Goal: Allow user to tag textual information to an object (geo location)

Use Case 1: As a user, I should be able to request the application to keep me logged in so that I do not have to go through the login screen every time I open the application upon successful login. This option should be provided at the login screen.

Tasks:
1. UI and functionality implementation 
2. Code review/ refactoring

Use Case 2: As a logged in user, I should be able to view the real-world objects on my mobile screen through the app interface. I should be able to give text as input to the application which could be tagged to a real-world object showing on my mobile screen

Tasks:
1. UI implementation to take input from user
2. Build services to push user data to database

Use Case 3: Test that all the labels and functionalities are available and working as expected for above use cases developed in Iteration 2

Tasks:
1. Writing and executing test cases using testing framework
2. Code review and refactoring

###### c. Goal: Guest login to try application without signing up

Use case 1: As a new user, I should be able to login into the application as a Guest without signing up

Tasks:
1. Insert a link with label "TRY IT NOW" which allows user to login to the application without signing up

###### d. Goal: Research to set up database on cloud

Use case 1: As a user, I should be able to use the application on cloud. The database should be available on the cloud rather than running on a local machine which may not be available all the times.

Tasks:
1. Research options to setup database on cloud and to move existing data from the local database to cloud. Sync application data to database automatically

Tasks pushed to next Iteration (2):
1. The user should be able to reset the password using registered email.
2. Full test coverage is not done.

###### Take Away from Iteration 1:

What done well:
1. Team is active and engaged in work

To consider:
1. Needs to concentrate on in-time deliveries, stick to planned schedule
2. Required to focus on improving technical skills
3. Pro-activeness to bug-fixing needs to improved
4. Sharing work and responsibilities among team should be focused (Do not depend/overload a member) 

#### Iteration 3 (10/30/2017 - 11/26/2017) Plan:

###### a. Goal: Finish moved tasks from Iteration 2

Use Case 1: As a user, I should be able to reset the password using registered email.

Use Case 2(Test): Provide full test coverage for use cases developed in iteration 2.

###### b. Goal: Implement set up database on cloud

Use case 1: As a user, I should be able to use the application on cloud. The database should be available on the cloud rather than running on a local machine which may not be available all the times.

Tasks:
1. Implement setup database on cloud and to move existing data from the local database to cloud. Sync application data to database automatically

###### c. Goal: Able to view tags from different users

Use case 1: As a user, I should be able to look at the tags added by different users at a particular location  

Tasks:
1. UI Implementation
2. Database Services implementation
         