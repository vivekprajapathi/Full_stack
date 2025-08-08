from flask import Flask



app = Flask(\_\_name\_\_)------------> creating route

@app.route('/')

def index():---------------------> This is like a homepage 

&nbsp;   return "Hello, World!"



@app.route('/1')--------------------> this is the product ( 

def index1():

&nbsp;   return "Hello, World! this is the first page"

@app.route('/3)

def index3():

&nbsp;   return "flask is running"

@app.route('/2')

def inde2():

&nbsp;   return "Hello, World this is the second page"











if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()











---------------------------------------------------------------------------------------------------------

from flask import Flask

from flask\_mysqldb import MySQL 

app = Flask(\_\_name\_\_)

app.config\['MYSQL\_HOST'] = 'localhost'

app.config\['MYSQL\_USER'] = 'root'

app.config\['MYSQL\_PASSWORD'] = 'roottoor'  

app.config\['MYSQL\_DB'] = 'vivek'

mysql = MySQL(app)    ---------------> passing app data to my sql (MySQL is a variable)



@app.route('/')

def index():

&nbsp;   return "Hello, World!"



@app.route('/1')

def index1():

&nbsp;   return "Hello, World! this is the first page"



@app.route('/2')

def inde2():

&nbsp;   return "Hello, World this is the second page"











if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()









-----------------------------------------------------------------------------------------------------------

from flask import Flask

from flask\_mysqldb import MySQL 

app = Flask(\_\_name\_\_)

app.config\['MYSQL\_HOST'] = 'localhost'

app.config\['MYSQL\_USER'] = 'root'

app.config\['MYSQL\_PASSWORD'] = 'roottoor'  

app.config\['MYSQL\_DB'] = 'vivek'

mysql = MySQL(app)    



@app.route('/')

def index():

&nbsp;   return "Hello, World!"



@app.route('/getdata')

def getdata():

&nbsp;   cur = mysql.connection.cursor()----------------------------------------->this is like a pointer it is going to MySQL then select the table Vivek and use all the data in table 

&nbsp;   cur.execute("SELECT \* FROM blog")

&nbsp;   results = cur.fetchall()

&nbsp;   cur.close()

&nbsp;   return jsonify(results)















if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()

---------------------------------------------------------------------------------------------------------------

INSTEAD OF HTML WE ARE USING POST MAN 

FOR INSTANT CHECKING OF DATA UPDATE 



from flask import Flask,jsonify,request;

from flask\_mysqldb import MySQL 

app = Flask(\_\_name\_\_)

app.config\['MYSQL\_HOST'] = 'localhost'

app.config\['MYSQL\_USER'] = 'root'

app.config\['MYSQL\_PASSWORD'] = 'roottoor'  

app.config\['MYSQL\_DB'] = 'vivek'

mysql = MySQL(app)    



@app.route('/')

def index():

&nbsp;   return "Hello, World!"



@app.route('/getdata',methods=\['Post'])

def getdata():

&nbsp;   title = request.form.get('title')

&nbsp;   content = request.form.get('content')

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("INSERT INTO blog(title, content) VALUES(%s, %s)", (title, content))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"















if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()











what anall we did



1 FIRST WE INSTALLED POSTMAN 

2\. SIGNED IN 

3\. WENT TO NEW COLLECTION 

4\. CREATED A NEW COLLECTION NAME AS PRAJAPATHI 

5\. UNDER PRAJAPATHI I GAVE NEW REQUEST 

6\. WENT TO XWWW BLA BLA , AND GAVE THE TITLE AND CONTENT 

7.FINALLY WE SENT THE REQUEST 

8\. WE GOT A MSG OF SUCCESFUL , BUT THE DATABASE WAS NOT UPADTED BCUX IN OUR ROUTE WE DIDNT DEFINE THE METHOD SO WE CHANGED @app.route('/getdata') TO ------>@app.route('/getdata',methods=\['Post'])

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

from flask import Flask,jsonify,request;

from flask\_mysqldb import MySQL 

app = Flask(\_\_name\_\_)

app.config\['MYSQL\_HOST'] = 'localhost'

app.config\['MYSQL\_USER'] = 'root'

app.config\['MYSQL\_PASSWORD'] = 'roottoor'  

app.config\['MYSQL\_DB'] = 'vivek'

mysql = MySQL(app)    



@app.route('/')

def index():

&nbsp;   return "Hello, World!"



@app.route('/getdata',methods=\['Post'])

def getdata():

&nbsp;   title = request.form.get('title')

&nbsp;   content = request.form.get('content')

&nbsp;   print (title, content)

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("INSERT INTO blog(title, content) VALUES(%s, %s)", (title, content))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"



@app.route('/deletedata')

def getdata2():

&nbsp;   # title = request.form.get('title')

&nbsp;   # content = request.form.get('content')

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("DELETE FROM blog WHERE id<%s", (4,))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"















if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()





errors i encountered 

1\. one of the columns was accepting the value while the second column was not 







--------------------------------------------------------------------------------------------------------------------------------------------------------

from flask import Flask,jsonify,request;

from flask\_mysqldb import MySQL 

app = Flask(\_\_name\_\_)

app.config\['MYSQL\_HOST'] = 'localhost'

app.config\['MYSQL\_USER'] = 'root'

app.config\['MYSQL\_PASSWORD'] = 'roottoor'  

app.config\['MYSQL\_DB'] = 'vivek'

mysql = MySQL(app)    



@app.route('/')

def index():

&nbsp;   return "Hello, World!"



@app.route('/getdata',methods=\['Post'])

def getdata():

&nbsp;   **json = request.get\_json()----------> these are the changes we made instead of using form arg we will directly use json**

    **title = json.get('title')**

    **content =json.get('content')**

&nbsp;   print (title, content)

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("INSERT INTO blog(title, content) VALUES(%s, %s)", (title, content))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"



@app.route('/deletedata')

def getdata2():

&nbsp;   # title = request.form.get('title')

&nbsp;   # content = request.form.get('content')

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("DELETE FROM blog WHERE id<%s", (4,))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"

















if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()







**json = request.get\_json() we r taking the data from the frontend in JSON format , when we use form we were only calling html** 

title = json.get("title")

content = json.get("content)



**flask run --debug**



**-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------**



from flask import Flask,jsonify,request;

from flask\_mysqldb import MySQL 

app = Flask(\_\_name\_\_)

app.config\['MYSQL\_HOST'] = 'localhost'

app.config\['MYSQL\_USER'] = 'root'

app.config\['MYSQL\_PASSWORD'] = 'roottoor'  

app.config\['MYSQL\_DB'] = 'vivek'

mysql = MySQL(app)    



@app.route('/')

def index():

&nbsp;   return "Hello, World!"



@app.route('/getdata',methods=\['Post'])

def getdata():

&nbsp;   json = request.get\_json()

&nbsp;   title = json.get('title')

&nbsp;   content =json.get('content')

&nbsp;   print (title, content)

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("INSERT INTO blog(title, content) VALUES(%s, %s)", (title, content))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"



***Create a post rest api for update yhe blog below sample request (/update)***

***{***

    ***"id":"4",***

    ***"title":"jjj",***

    ***"content":"bbb"***

***}***



**@app.route('/updatedata',methods=\['Post'])**

**def updatedata():**

    **json = request.get\_json()**

    **id = json.get('id')**

    **title = json.get('title')**

    **content =json.get('content')**

    **print (title, content)**

    **cur = mysql.connection.cursor()**

    **cur.execute("UPDATE BLOG set title=%s,content=%s where id=%s", (title, content, id))**

    **mysql.connection.commit()**

   

    **cur.close()**

    **return "successful"**



@app.route('/deletedata')

def getdata2():

&nbsp;   # title = request.form.get('title')

&nbsp;   # content = request.form.get('content')

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("DELETE FROM blog WHERE id<%s", (4,))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"





if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()





-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

from flask import Flask,jsonify,request;

from flask\_mysqldb import MySQL 

app = Flask(\_\_name\_\_)

app.config\['MYSQL\_HOST'] = 'localhost'

app.config\['MYSQL\_USER'] = 'root'

app.config\['MYSQL\_PASSWORD'] = 'roottoor'  

app.config\['MYSQL\_DB'] = 'vivek'

mysql = MySQL(app)    



@app.route('/')

def index():

&nbsp;   return "Hello, World!"



@app.route('/getdata',methods=\['Post'])

def getdata():

&nbsp;   json = request.get\_json()

&nbsp;   title = json.get('title')

&nbsp;   content =json.get('content')

&nbsp;   print (title, content)

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("INSERT INTO blog(title, content) VALUES(%s, %s)", (title, content))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"



@app.route('/updatedata',methods=\['Post'])

def updatedata():

&nbsp;   json = request.get\_json()

&nbsp;   id = json.get('id')

&nbsp;   title = json.get('title')

&nbsp;   content =json.get('content')

&nbsp;   print (title, content)

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("UPDATE BLOG set title=%s,content=%s where id=%s", (title, content, id))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"



@app.route('/deletedata',methods=\['Post'])

def getdata2():

&nbsp;   json = request.get\_json()

&nbsp;   id = json.get('id')

&nbsp;   # title = request.form.get('title')

&nbsp;   # content = request.form.get('content')

&nbsp;   cur = mysql.connection.cursor()

&nbsp;   cur.execute("DELETE FROM blog WHERE id=%s", (id,))

&nbsp;   mysql.connection.commit()

&nbsp;  

&nbsp;   cur.close()

&nbsp;   return "successful"



***Create a post rest api for select yhe blog below sample request*** 
------------------------------------------------------------------------------------------------------
'use client';

import { useState } from "react";

export default function Home() {
    const[userList, setUserList] = useState([]);
    const getData = async () => {
        const url = "https://www.apirequest.in/user/api/";
        try {
            const response = await fetch(url);
            if (!response.ok) {
                throw new Error(`Response status: ${response.status}`);
            }

            const json = await response.json();
            setUserList(json);
            console.log(json);
        } catch (error) {
            console.error(error.message);
        }
    }
    return (
        <div>
            {
                userList.map((obj,index) => {
                    return (
                        <div key={index}>
                            <h1>{obj.name}</h1>
                        </div>
                    );
                
                })
                
            }
        <button onClick={getData}> click to get user datatype </button>
        
    </div>
) 
}
by using usestate we r getting our dats


-----------------------------------------------------------------------------------------------------------







**@app.route('/selectdata',methods=\['GET'])**

**def selectdata():**

    **cur = mysql.connection.cursor()**

    **cur.execute("SELECT \* FROM blog")**

    **result = cur.fetchall()**

    **cur.close()**

    **return jsonify(result)**

















if \_\_name\_\_ == '\_\_main\_\_':

&nbsp;   app.run()





------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**REACT and NODE**

**commands used** 



1. **npx create-next-app**






---------------------------------------------------------------------------------------
How to integrate in js for GET & POST
In javascript if we want to integrate rest api we can use below code is for get api.

async function getData() {
  const url = "https://apirequest.in/users/";
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }

    const json = await response.json();
    console.log(json);
  } catch (error) {
    console.error(error.message);
  }
}
                
In javascript if we want to integrate rest api we can use below code is for POST api.

 
async function postData() {
  const url = "https://apirequest.in/users/";
  try {
    let data = {
      "email":"sampleemail@gmail.com",
      "password":"samplepassword"
    }
    const response = await fetch(url,{"method":"POST",body:JSON.stringify(data)});
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }

    const json = await response.json();
    console.log(json);
  } catch (error) {
    console.error(error.message);
  }
}
                
What is Apirequest.in
ApiRequest.in is a simulated application programming interface that mimics the behavior of a real, functional API without actually connecting to any backend systems or databases.
These mock APIs are designed to provide developers with a way to test and interact with an API during the development process, even before the actual API has been built or integrated.
By creating a fake REST API, developers can write and test their client-side code, experiment with different API endpoints and data structures, and validate their application's functionality without relying on the real API being available.
Overall, fake REST APIs are a valuable tool in the modern software development toolkit, enabling teams to work more efficiently and deliver higher-quality applications.
------------------------------------------------------------------------------------------------------------------------------------
Ho to use fetch bla bla bla
 code
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <h1>This api is connected</h1>
    <button onclick="getData()">Click here</button>

</body>
<script>
    async function getData() {
  const url = "https://www.apirequest.in/user/api/";
  try {
    const response = await fetch(url);
    if (!response.ok) {
      throw new Error(`Response status: ${response.status}`);
    }

    const json = await response.json();
    console.log(json);
  } catch (error) {
    console.error(error.message);
  }
}
    getData();      
</script>
</html>
------------------------------------------------------------------------------------------------------------------------------------------------------------------
how to use rest api in nextjs

export default function Home() {
    const getData = async () => {
        const url = "https://www.apirequest.in/user/api/";
        try {
            const response = await fetch(url);
            if (!response.ok) {
                throw new Error(`Response status: ${response.status}`);
            }

            const json = await response.json();
            console.log(json);
        } catch (error) {
            console.error(error.message);
        }
    }
    return (
        <div>
        <button onClick={getData}> click to get user datatype </button>
        <h1>This is my home</h1>
    </div>
) 
}

we r getting run time error 
go to myapp-> directory use npm
Runtime Error
Server


Event handlers cannot be passed to Client Component props.
  <button onClick={function getData} children=...>
                  ^^^^^^^^^^^^^^^^^^
If you need interactivity, consider converting part of this to a Client Component.

Call Stack
7

Show 5 ignore-listed frame(s)
stringify
<anonymous>
stringify
<anonymous>

*****************************************************************************************







'use client';

import { useState } from "react";

export default function Home() {
    const[userList, setUserList] = useState([]);
    const getData = async () => {
        const url = "https://www.apirequest.in/user/api/";
        try {
            const response = await fetch(url);
            if (!response.ok) {
                throw new Error(`Response status: ${response.status}`);
            }

            const json = await response.json();
            setUserList(json);
            console.log(json);
        } catch (error) {
            console.error(error.message);
        }
    }
    return (
        <div>
            {
                userList.map((obj,index) => {
                    return (
                        <div key={index}>
                            <h1>{obj.name}</h1>
                            <h2>{obj.email}</h2>
                            <h3>{obj.phone}</h3>
                            <h4>{obj.address}</h4>  
                        </div>
                    );
                
                })
                
            }
        <button onClick={getData}> click to get user datatype </button>
        
    </div>
) 
}

output
Lydia Max
Lydia@apirequest.in
Yara Horn
Yara@apirequest.in
Wilson Torres
Wilson@apirequest.in
Violet Young
Violet@apirequest.in
Asher Bernal
Asher@apirequest.in
Emmeline Carlson
Emmeline@apirequest.in
Paul Lane
Paul@apirequest.in
Amy Hill
Amy@apirequest.in
Isaac Gomez
Isaac@apirequest.in
Natalie Mays
Natalie@apirequest.in
Jadiel Valencia
Jadiel@apirequest.in
Maddison Brady
Maddison@apirequest.in
Reed Cabrera
Reed@apirequest.in
Daleyza Jensen
Daleyza@apirequest.in
Cash Strickland
Cash@apirequest.in
Nia Ward
Nia@apirequest.in
Jameson Hernandez
Jameson@apirequest.in
click to get user datatype


to show image we shld use diff tag or method
========================================================================================================================================
to add image we shld use image tag 
that is 
return (
        <div>
            {
                userList.map((obj,index) => {
                    return (
                        <div key={index}>
                            <img src={obj.img}  />
                            <h1>{obj.name}</h1>
                            <h2>{obj.email}</h2>
                            <h3>{obj.image}</h3>
                            <h4>{obj.address}</h4>  
                        </div>
                    );
                
                })
                
            }
        <button onClick={getData}> click to get user datatype </button>
        
    </div>
) 
}=====================================================================================================================================================================






