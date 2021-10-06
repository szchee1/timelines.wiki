Welcome to the **_timelines_** project wiki!

# Background
This web app was a project I initiated and worked on during my time with a CRM Ops team, but later on was scrapped as the broader marketing department decided to go with a third-party project management app. It was inspired given that
* The Gsheets we were using to track projects was becoming convoluted, messy, and unmanageable. It was challenging to view at-a-glance the latest update.
* Apart from some basic metrics, the data logged on Gsheets was largely unstructured. It was difficult to make sense of overall operational efforts and decide where to improve or highlight bottlenecks. We needed to gather data in a more consistent format in order to start analysing operational metrics effectively.

# Tech Stack
* Django
* HTML
* CSS
* jQuery & vanilla JS

# How to Navigate the App
### Web App URL
https://crm-timelines.herokuapp.com/timelines

### Login Credentials
* Username: guest
* Password: 7im3lin3s

### App Interface
Main interface consists of a weekly calendar at the top, followed by projects on the page's main body.
To display a breakdown of the project tasks, click once on the timeline bar to expand or collapse the view:
![App Interface](https://github.com/szchee1/timelines/blob/main/readme_images/interface_1.png)

Each project entails a summary and list of tasks:
![Project Details](https://github.com/szchee1/timelines/blob/main/readme_images/interface_2.png)

To download a CSV of the project metrics for analysis, navigate to the menu icon on the top left corner of the page, and select your report under _**REPORTS**_ section:<br>
![Download Report](https://github.com/szchee1/timelines/blob/main/readme_images/interface_3.png)

Here's a preview of the downloaded reports:<br>
* _**Project Tasks**_ report
![Report Preview](https://github.com/szchee1/timelines/blob/main/readme_images/interface_3b.png)
* _**Resource Utilization (RU)**_ report
![Report Preview](https://github.com/szchee1/timelines/blob/main/readme_images/interface_4.png)



