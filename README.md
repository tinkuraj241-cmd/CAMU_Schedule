# Ex08 CAMU Schedule using Bootstrap
## Date:9-12-2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<html>
<head>
    <title>Semester Timetable</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f5f8fc;
        }

        .header-images {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 20px;
            margin-bottom: 20px;
            flex-wrap: wrap;
        }

        .header-images img {
            height: 80px;
            width: auto;
        }

        th {
            background-color: #9ee7ff !important;
        }

        td, th {
            text-align: center;
            vertical-align: middle;
            padding: 12px !important;
        }

        .break {
            background-color: #ffe5a0 !important;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="container-fluid">

        <div class="header-images">
            <img src="svaeetha image.png" alt="Saveetha Logo">
            <img src="header.jpeg" alt="Header">
            <img src="name.jpeg" alt="Name and Register Number">
        </div>

        <h3 class="text-center mb-4">Semester Timetable</h3>

        <div class="table-responsive">

            <table class="table table-bordered table-striped table-hover text-center">

                <thead>
                    <tr>
                        <th>Days</th>
                        <th>8-9:30</th>
                        <th>9:30-11:30</th>
                        <th>11:30-1:15</th>
                        <th>1:30-2:45</th>
                        <th>3:00-4:30</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td>Monday</td>
                        <td>Fundamentals of Web Applications</td>
                        <td>Python Programming</td>
                        <td rowspan="6" class="break">
                            B<br>R<br>E<br>A<br>K
                        </td>
                        <td>-</td>
                        <td>Computer Architecture</td>
                    </tr>

                    <tr>
                        <td>Tuesday</td>
                        <td>Fundamentals of Web Applications</td>
                        <td>Engineering Designing and Modelling</td>
                        <td>-</td>
                        <td>German A1 Basic</td>
                    </tr>

                    <tr>
                        <td>Wednesday</td>
                        <td>Statics and Numerical Methods</td>
                        <td>-</td>
                        <td>-</td>
                        <td>Computer Architecture</td>
                    </tr>

                    <tr>
                        <td>Thursday</td>
                        <td>Python Programming</td>
                        <td>-</td>
                        <td>-</td>
                        <td>German A1 Basic</td>
                    </tr>

                    <tr>
                        <td>Friday</td>
                        <td>Python Programming</td>
                        <td>-</td>
                        <td>-</td>
                        <td>-</td>
                    </tr>

                    <tr>
                        <td>Saturday</td>
                        <td>Statics and Numerical Methods</td>
                        <td>Engineering Designing and Modelling</td>
                        <td>Fundamentals of Web Applications</td>
                        <td>-</td>
                    </tr>
                </tbody>

            </table>

        </div>
    </div>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```


## OUTPUT:

![alt text](<Screenshot 2026-12-09 223442.png>)

## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
