rails s -b $IP -p $PORT
http://docs.railsbridge.org/installfest/windows
Create a new workspace
1.	 Rails-workspace
2.	Choose ruby template
3.	cd
4.	rm -r workspace
5.	ls
6.	mkdir workspace
7.	cd workspace
8.	clear
9.	###Terminal
10.	cd
11.	cd workspace
12.	rvm install 2.3.3
13.	rvm --default use 2.3.3
14.	rvm gemset list
15.	rvm gemset create todo
16.	rvm gemset list
17.	rails -v
18.	rvm --default use ruby-2.3.3@todo
19.	gem install rails -v 5.0.0 --no-ri --no-rdoc
20.	gem install rails -v 5.0.1
21.	
22.	ruby -v
23.	rails -v
24.	rvm --default use ruby-2.3.3@todo
25.	rails new saasapp
26.	cd saasapp
27.	touch .rvmrc
28.	c9 .rvmrc
29.	###.rvmrc
30.	rvm use 2.3.0@saasapp
31.	###Terminal
32.	cd ..
33.	cd saasapp
34.	y
35.	rvm rvmrc to .ruby-version
36.	rm .rvmrc
37.	rails generate scaffold topic title:string description:text
38.	rake db:migrate
39.	Run server
40.	Pushed to git - git@github.com:sxfinkel/todo.git
41.	Deploy to heroku - http://docs.railsbridge.org/intro-to-rails/deploying_to_heroku
42.	Step 1: Create a Heroku application
43.	Type this in the terminal:
44.	heroku create
45.	heroku create registers a new application on Heroku's system. You should see some output including your new app's URL.
46.	Step 2: Edit the Gemfile
47.	Each application has its own Gemfile. Be sure you're opening the one inside your app's folder.
48.	Heroku will run our application slightly differently than our development computer does, which requires us to make a small change to our Gemfile.
49.	Open the file called Gemfile in Sublime Text, or your preferred editor, and find the line containing:
50.	gem 'sqlite3'
51.	Remove that line and replace it with:
52.	group :development, :test do
53.	  gem 'sqlite3'
54.	end
55.	
56.	group :production do
57.	  gem 'pg'
58.	end
59.	Step 3: Apply the Gemfile changes
60.	Type this in the terminal:
61.	bundle install --without production
62.	Every time the Gemfile changes, you need to run bundle install for the changes to be processed. The processed version of the changes is stored in another file called Gemfile.lock.
63.	Here we are bundling without the gems in the group production.
64.	Step 4: Commit the Gemfile changes
65.	There are now changes to Gemfile and Gemfile.lock that need to be committed before we can push to Heroku.
66.	Type this in the terminal:
67.	git add .
68.	git commit -m "Changed Gemfile for Heroku"
69.	There is a period after the word add in the first line.
70.	Step 5: Commit any pending changes to git
71.	Heroku will only receive the files we've committed into our local git repository. So we need to make sure all changed files have been committed.
72.	Type this in the terminal:
73.	git status
74.	git status shows you any pending changes you've created. If it has no output, you're already ready to deploy! Otherwise...
75.	Type this in the terminal:
76.	git add .
77.	git commit -m "Some helpful message for your future self"
78.	Your commit message should reference whatever your outstanding changes are: something like "Added votes to the topics index".
79.	Step 6: Push changes to Heroku
80.	Type this in the terminal:
81.	git push heroku master
82.	This takes all changes you've committed locally and pushes them to Heroku.
83.	Step 7: Run database migrations on Heroku
84.	Type this in the terminal:
85.	heroku run rake db:migrate
86.	This tells Heroku to run your migrations on its database, like running rake db:migrate locally.
87.	Heroku's database is separate from the one on your computer, which means it needs to be updated every time you make changes to the structure of your database.
88.	It also means that you'll not see any of the data you entered into the sqlite3 database on your computer.
89.	Step 8: Visit your application
90.	Type this in the terminal:
91.	heroku open
92.	This opens the new application in your browser.
93.	Explanation
To deploy your todoapp to production, create an account with heroku, ensure you confirm the account by clicking on the link in your email address. Then pull up your gemfile, move the sqlite3 gem to group development, test (ensure it's no longer in the top/main area of your gemfile) Add the following group at the bottom:
group :production do
  gem 'pg'
end
Then run:
bundle install --without production
Then do another commit to capture the updates and modify the gemfile.lock file
•	git add –A
•	git commit -m "make app production ready"
•	git push
Then log-in to your heroku account:
heroku login
Enter in your email and password for your heroku account
Add your public ssh key to your heroku account:
heroku keys:add
Enter when asked whether to upload public ssh key to heroku: Y
Create a new production app in heroku:
heroku create
Rename it to something you like:
heroku rename yourname-todoapp
Deploy your local app to heroku:
git push heroku master
Then run the migrations in heroku:
heroku run rails db:migrate
Now check out your app at yourname-todoapp.herokuapp.com
 
New stuff 3/14/2017
You can find the footer code in the github repo of the app:
github.com/proror5railsudemy/myrecipes
Complete the SQL tutorial upto SQL Delete in the w3schools SQL portion:
www.w3schools.com/sql
Read about ActiveRecord associations in guides.rubyonrails.org
Databases:
1.	 create table - rails generate migration create_todos
2.	Rake:db:setup – We can simply give, it will do all the rake task which is require for database creation and migration
3.	rake db:migrate
4.	Create a model for the database.  Like users.rb or todos.rb
•	class  User < ApplicationRecord
•	  
•	
•	End

#Create a new migration to fix wrong column name.  This is cleaner.
#rails generate migration change_column_in_recipes
class ChangeColumnInRecipes < ActiveRecord::Migration[5.0]
  def change
    rename_column :recipes, :email, :description
    change_column :recipes, :description, :text
  end
end
#then run rails db:migrate to update the columns
#recipe.rb – see below

#active record asserts
-look this up for tdd – guides.rubyonrails.org/testing.html
class Recipe < ApplicationRecord   
end
 
To get all paths added instead of adding all in the routes file just add the following
1.	resources :recipes to routes file
2.	then type rails routes | grep recipe and you then get paths






