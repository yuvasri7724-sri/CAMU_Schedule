# Ex08 CAMU Schedule using Bootstrap
## Date:
### Reg:26013647
## Name:G.Yuvasri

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Timetable Schedule</title>
    <!-- Step 4: Bootstrap 5 CDN Link -->
    <link href="https://jsdelivr.net" rel="stylesheet">
</head>
<body class="bg-light d-flex flex-column min-vh-100">

    <!-- Step 7: Header -->
    <header class="bg-primary text-white text-center py-4 shadow-sm">
        <div class="container">
            <h1 class="display-6 fw-bold mb-1">CAMU Academic Schedule</h1>
            <p class="lead mb-0">Department of Computer Science and Engineering — Odd Semester</p>
        </div>
    </header>

    <!-- Main Content -->
    <main class="container my-5 flex-grow-1">
        <div class="card shadow border-0">
            <div class="card-header bg-dark text-white d-flex justify-content-between align-items-center py-3">
                <h5 class="mb-0">Weekly Class Timetable</h5>
                <span class="badge bg-info text-dark">Slot: Batch A</span>
            </div>
            
            <div class="card-body p-4">
                <!-- Step 5 & 6: Responsive Table with Bootstrap Classes -->
                <div class="table-responsive">
                    <table class="table table-bordered table-striped table-hover text-center align-middle mb-0">
                        <thead class="table-primary">
                            <tr>
                                <th scope="col">Day / Time</th>
                                <th scope="col">8:00 AM - 9:00 AM</th>
                                <th scope="col">9:00 AM - 10:00 AM</th>
                                <th scope="col">10:00 AM - 10:15 AM</th>
                                <th scope="col">10:15 AM - 11:15 AM</th>
                                <th scope="col">11:15 AM - 12:15 PM</th>
                                <th scope="col">12:15 PM - 1:15 PM</th>
                                <th scope="col">1:15 PM - 3:00 PM</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <th scope="row" class="table-secondary">Monday</th>
                                <td>19AI414 - Web Tech</td>
                                <td>19CS405 - Operating Systems</td>
                                <td rowspan="5" class="table-warning fw-bold">BREAK</td>
                                <td>19MA211 - Statistics</td>
                                <td>19CS406 - Computer Networks</td>
                                <td rowspan="5" class="table-success fw-bold">LUNCH</td>
                                <td class="table-info">19AI414 - Web Tech Lab</td>
                            </tr>
                            <tr>
                                <th scope="row" class="table-secondary">Tuesday</th>
                                <td>19CS406 - Computer Networks</td>
                                <td>19AI414 - Web Tech</td>
                                <td>19CS405 - Operating Systems</td>
                                <td>19EY701 - Soft Skills</td>
                                <td class="table-info">19CS405 - OS Lab</td>
                            </tr>
                            <tr>
                                <th scope="row" class="table-secondary">Wednesday</th>
                                <td>19MA211 - Statistics</td>
                                <td>19CS406 - Computer Networks</td>
                                <td>19AI414 - Web Tech</td>
                                <td>Mentor Meet</td>
                                <td>Library / Self Study</td>
                            </tr>
                            <tr>
                                <th scope="row" class="table-secondary">Thursday</th>
                                <td>19CS405 - Operating Systems</td>
                                <td>19MA211 - Statistics</td>
                                <td>19EY701 - Soft Skills</td>
                                <td>19AI414 - Web Tech</td>
                                <td class="table-info">19CS406 - Networks Lab</td>
                            </tr>
                            <tr>
                                <th scope="row" class="table-secondary">Friday</th>
                                <td>19EY701 - Soft Skills</td>
                                <td>19CS405 - Operating Systems</td>
                                <td>19CS406 - Computer Networks</td>
                                <td>19MA211 - Statistics</td>
                                <td>Sports / Club Activity</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </main>

    <!-- Step 7: Footer -->
    <footer class="bg-dark text-white text-center py-3 mt-auto">
        <div class="container">
            <small>&copy; 2026 CAMU Academic Portal. All Rights Reserved.</small>
        </div>
    </footer>

    <!-- Bootstrap JS Bundle -->
    <script src="https://jsdelivr.net"></script>
</body>
</html>
```

## OUTPUT:
![alt text](<Screenshot 2026-12-10 120940.png>)


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
