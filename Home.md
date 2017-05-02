![](media/image1.png){width="2.4166666666666665in"
height="1.9791666666666667in"}

**University of Dhaka**

**Department of Computer Science and Engineering**

**CSE – 1211**

**Object Oriented Programming** **Lab Project**

**ShopAdvisor**

**Submitted by-**

1.  Tanjid Hasan Tonmoy \[Roll: SH – 09\]

2.  Sakib Hasan \[Roll: AE – 63\]

**Submitted to –**

Asma Enayet,Lecturer, CSE,DU

Md. Shiplu Hawlader,Lecturer, CSE, DU

**Submission Date:** 03 May, 2017

            > **Table of Contents**                 
  --------- --------------------------------------- -----------
                                                    
  > *No.*   > *Contents*                            > *Pages*
                                                    
  > *1.*    > *Introduction*                        > *03*
                                                    
  > *2.*    > *Project Name*                        > *03*
                                                    
  > *3.*    > *Application Objective*               > *03*
                                                    
  > *4.*    > *Project Outline*                     > *04*
                                                    
  > *5.*    > *Main Features*                       > *04*
                                                    
  > *6.*    > *Special Features*                    > *05*
                                                    
  > *7.*    > *Coding Challenges*                   > *05*
                                                    
  > *8.*    > *Graphical Enhancements and Coding*   > *07*
                                                    
  > *9.*    > *Flowchart*                           > *08*
                                                    
  > *10.*   > *Graphical User Interface*            > *09*
                                                    
  > *11.*   > *Project Layout and Overview*         > *12*
                                                    
  > *12.*   > *Conclusion*                          > *12*
                                                    
  > *13.*   > *References*                          > *12*
                                                    

*\
*

**Introduction:**

The project was aimed at making the students familiar with the use of
Object Oriented programming language in a practical manner using a
graphical user interface as well as socket programming. We used JavaFX
for graphical user interface. The aim was to encourage object oriented
design and taking advantage of features that an object-oriented language
such as java provides.

**Project name:**

ShopAdvisor

**Project introduction:**

The project, application software named “ShopAdvisor”, is intended not
only to help the customers to find the best deals as well as the sellers
of different products to find more customers and orders. This
application is only compatible with personal desktop/Laptops at the
moment but has the scope of taking advantage of the multi-platform
support of the java programming language.

**Application objective:**

The main purpose of the project is to create a platform that that
enables customers to find the best product suited for them and encourage
competition among sellers to provide the best deals. Special attention
has been paid to the design and structure of the application so that the
user experience is always pleasant while using the application.

The application doesn’t require any special knowledge of the user to use
the application as we tried to make the experience as simple and
friendly as possible. This project was an opportunity to implement the
ideas we have, using the JAVA programming language, in practical by
solving real life problems. We tried to make sure the user feels ease
buying or selling through the application.

In this application, we have given the users to buy and sell products as
well as compare same products of different sellers/brands online. So,
the buyers can order and get the desired products by comparing them
sitting at home and sellers get more customers as well.

**Project outline:**

This application is very helpful for the users who want to buy products
comparing with other brands/shops. At first the user needs to sign in or
sign up in case he or she does not have an account. There are two
options for signing up, as “Seller” or as “Buyer”. After signing up he
must sign in to continue to the next pages.

There are two types of users, buyer and seller. These two types of users
get different kind of user experience and functionality from this
application.

The buyers are shown a window where they can find different products
along with their prices on different shops. Even they can order the
desired products of any specific shop they want. Moreover, there are
options on the menu pane to find the seller information (location,
number, availability and specialty). They even can give feedback and
review on the different sellers about their product and service through
the Feedback section. They also can contact the developers to inform
about any issue of the program and learn about the program.

For sellers, there will be a window to get the orders of the customers
immediately and to clear the records if delivered. If any seller is new
to this program they can register through the instruction given on the
other tab of the page to get their products on the list. Sellers can
even the customers’ feedback to improve their service and quality of the
products.

**Main features:**

-   **Multiple sellers**: What separates this application from other
    shopping applications is that there are multiple sellers of each
    product which promotes competition and provides the best deals for
    the customers.

-   **Individual accounts**: This application enables every individual
    user to have their individual accounts for signing in. Privacy and
    personal data is ensured to be safe with the app. As 2 users can’t
    have same username in this app and their data is only saved in the
    server, so no one can get access to other’s account.

-   **Comparing data tables**: One of the most important aim of this app
    is to find the best deal of a product for the user comparing the
    prices among different shops.

-   **Online Orders:** Customers can simultaneously order different
    products of different sellers at the same time. For now, Cash on
    Delivery system is enabled.

-   **Feedback and Support:** Customers can give feedback through the
    option given as a survey in this application so that they can inform
    sellers about issues or complement of products and service. Moreover
    sellers can also learn about the reaction of the customers easily.

-   **Get Orders:** For the Sellers, we put the option to receive the
    orders of the product instantly as the customer orders. They get the
    list of orders along with the information of the customers as well.

-   **Delivery clearing:** After the completion of ensuring the
    deliveries sellers can remove their data by selecting and pressing
    “Delete” button.

**Special features:**

1.  **Saving user history:** History of purchases is saved for each
    individual account which the user can see presented in a table at
    any time. For sellers the orders are also logged in a file.

2.  **User-friendly interface and simplicity:** The user interface is
    very friendly. Navigation in the application is also very simple and
    intuitive. This application is really easy to use. The controls and
    the user interface is easy to understand and use. There is no sign
    of complexity anywhere of this app.

3.  **Application website**: There is a website for this application
    made with Google site. Although it is not functionally a shopping
    site, it demonstrates the capability and extensibility of the
    application. There is WebView component in the application to access
    the site.

4.  **Different Graphical User Interfaces: **

> We created two different types of UIs for sellers and buyers as they
> have different purpose to use this application. The two UIs have
> different looks and options. Both work differently as well. We tried
> to make GUIs compatible for both kinds of the clients.

1.  **Resizable Windows:** The window size of the application is set at
    an optimal size for better looking by default. But the user can
    resize windows anytime and anyway he/she wants.

2.  **Sign out option**: The user can sign out at any time allowing
    flexibility in application.

[]{#page8 .anchor}**Coding Challenges:**

> There were three major parts in making this application. These three
> parts contained in three java packages in the project source code.
> These are explained in detail in the following paragraphs.

-   **Creating GUI:**

> The first challenge in making this application was making GUI. We used
> javaFX with FXML. **FXML** is an XML-based user interface markup
> language created by Oracle Corporation for defining the user interface
> of a JavaFX application. We used scene builder to construct layout
> using drag and drop. Scene builder automatically generates the FXML
> code for the UI and there are separate controller classes for each
> layout. The Controller class implements the **Initializable**
> interface. We use **@FXML** annotation to declare the adjacent
> object/variables defined as FXML file. Each controller has some action
> methods defined for each of the elements in each of the layout.
>
> The first GUI is Sign in or Sign Up. Both of which uses Grid Pane as
> container and has Labels, TextFields and Buttons. Action methods for
> the required components are defined in the controller class.
>
> Signing in leads to two different GUIs according to the user type. The
> First type of the user (buyer) leads to Customer GUI. The customer GUI
> has complex layout consisting of multiple panes, tables and images.
> The root of the UI is border pane with left and right anchor pane
> which can be hidden. This provides the user to have more space on the
> screen. In the center, there is a Vbox that contains the introduction
> and the product tables. The bottom of the Vbox has a Tab pane which
> contains different tabs for different types of products. The product
> tables use TableView which is sorted by the price of the products.
>
> Almost similar layout is used for the seller GUI where orders are
> shown in a ListView instead of the product tables.
>
> Each of the GUIs contains additional options which open WebView which
> loads content from the application’s Google Site.

-   **Handling data and files:**

> File operations: Since we are not using any database programs, we had
> to work with files. To do file operations efficiently, we designed
> classes that had methods to handle common file operations. Working
> with files is needed both on GUI side and client-server side.

-   **Socket Programming and multithreading:**

> The application relies on socket programming for the order process to
> work seamlessly. The server client relationship is as follows
>
> The main server should be running at all times. When a buyer clicks
> the order button, a client thread starts which take the list of
> products from the wish list table and sends it to the server as
> serializable object. Implementing the ‘Serializable’ interface allows
> objects of a class to be "serialized" which can then be sent as byte
> stream to the server. The client gives an ID to each order based on
> time. The server saves orders in files. The name of the file is
> determined by the seller of the product. By deserializing, we get
> objects of order class that makes it easier to implement. Orders for
> different sellers are saved in different files.
>
> When a seller signs in and clicks on refresh, the sync client starts
> and sends the name of the seller to the server. Then the server sends
> a file containing all the new orders. For sending files, we store the
> content in a byte array and then send it through output stream. The
> order is saved on the client (seller's) machine, and the order is
> loaded from and displayed in GUI.
>
> The most important part of that is that the client and server should
> run concurrently with the program where the GUIs are rendered and
> other processes go on. Multiple clients must also be able to connect
> at the same time. That is why we used threads. The server and client
> are both threads. The only job of the server thread is to start a
> server socket and wait for connection. When a client connects, the
> server starts a worker thread which opens the input and output stream.
> This mechanism allows multiple clients to be connected simultaneously.
> After a connection is established, a new thread does all the required
> processing for server IO. Another usage of multithreading was
> animating GUI components.

**Graphical Enhancement:**

-   We used JavaFX built in functions and used high quality images from
    the internet to make the graphics look nice. We chose JavaFX over
    swing for the following reasons-

    -   javafx has improved event handling than swing

    -   javafx can be styled with CSS

    -   javafx has more consistent controls

    -   animation is easier in javafx

    -   javafx supports modern touch devices

> **Swing** is not deprecated, and **Swing** applications continue to
> work. But no work is being done anymore to enhance **Swing**, and
> Oracle has made it clear that **JavaFX** is the future. So, JavaFX
> seemed to be the better option.

-   We used animations to make the interface nicer to look at.

-   We took advantage of CSS styling to make a nice interface throughout
    the application.

-   We tried to use stylish Buttons and backgrounds for making User
    interface more elegant and modern.

**Flowchart:**

![](media/image2.png){width="3.3506496062992124in"
height="3.2425404636920385in"}

![](media/image3.png){width="4.649350393700788in"
height="4.437250656167979in"}**\
**

**Sign in & Sign Up GUI:**

![](media/image4.png){width="3.01in" height="2.54in"}
![](media/image5.png){width="3.0874168853893265in" height="2.5625in"}

**Customer’s UI:**

![](media/image6.png){width="6.5in" height="3.808333333333333in"}

![](media/image7.png){width="3.0746259842519685in"
height="2.358208661417323in"}
![](media/image8.PNG){width="2.517684820647419in"
height="4.074627077865267in"}

![](media/image9.PNG){width="5.119402887139108in"
height="2.980010936132983in"}

**Sellers UI:**

![](media/image10.png){width="6.052174103237095in"
height="4.0075251531058615in"}

**Common Ui Component:**

![](media/image11.png){width="3.0in" height="1.20165791776028in"}
![](media/image12.PNG){width="3.183857174103237in"
height="1.8358202099737533in"}

**Overview and conclusion:**

The project was a very good way to encourage young students to develop
their skills and make something useful with their knowledge. This
project is a perfect example of all the exceptional things that can be
done with some basic JAVA programming.

This project will also encourage young minds who want to be a software
or game developer in the future. The project promotes originality and
creativity and the skill of working in a team.

The project also summarizes the basic tools of JAVA language as they had
to be implemented while making the project.

**Software and Resources used:**

-   JDK 8 (update 121)

-   Netbeans 8.2.0

-   Scene Builder

-   GitHub Desktop

-   Gimp & paint

**GitHub Repository Link**: <https://github.com/thTonmoy/ShopAdvisor>

> \~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

**Reference:**

1.  Java The Complete Reference - By Herbert Schildt

2.  <http://docs.oracle.com/javase/8/javase-clienttechnologies.htm>

3.  <https://www.google.com>

4.  https://www.youtube.com

5.  <https://www.javatpoint.com/>

6.  [www.javatutorialpoint.com/](http://www.javatutorialpoint.com/)

7.  <http://www.programmingsimplified.com>

8.  <http://en.wikipedia.org/>

9.  <https://stackoverflow.com/>

10. *http://www.dummies.com/programming/java/10-differences-between-javafx-and-swing/*

\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~\~

