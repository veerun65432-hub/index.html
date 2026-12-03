<!DOCTYPE index.html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BENAK N | Portfolio</title>
<p>BGS College of Engineering and Technology, Bengaluru</p>
<p>Department: Information Science and Engineering</p>

<style>
* {.profile-img {
    width: 250px;
    height: 250px;
    border-radius: 50%;
    object-fit: cover;
{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #080d19;
    color: white;
    line-height: 1.7;
}

header {
    background: #101a2c;
    padding: 18px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    position: sticky;
    top: 0;
    z-index: 10;
}

.logo {
    color: #00d9ff;
    font-size: 23px;
    font-weight: bold;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 15px;
    font-size: 14px;
}

nav a:hover {
    color: #00d9ff;
}

section {
    padding: 75px 8%;
}

.home {
    min-height: 85vh;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 35px;
}

.home h1 {
    font-size: 48px;
    margin: 10px 0;
}

.home h1 span {
    color: #00d9ff;
}

.home p {
    color: #b9c5d6;
    max-width: 550px;
}

.profile {
    width: 250px;
    height: 250px;
    border-radius: 50%;
    border: 5px solid #00d9ff;
    object-fit: cover;
}

.btn {
    display: inline-block;
    background: #00d9ff;
    color: #06101b;
    padding: 11px 22px;
    border-radius: 25px;
    text-decoration: none;
    margin-top: 20px;
    font-weight: bold;
}

.heading {
    color: #00d9ff;
    text-align: center;
    font-size: 32px;
    margin-bottom: 30px;
}

.card {
    background: #111d30;
    padding: 25px;
    border-radius: 14px;
    margin: 15px 0;
    border: 1px solid #25364e;
}

.card h3 {
    color: #00d9ff;
    margin-bottom: 10px;
}

.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}

.skill {
    background: #172840;
    padding: 14px;
    border-radius: 8px;
    text-align: center;
}

a {
    color: #00d9ff;
}

footer {
    text-align: center;
    background: #101a2c;
    padding: 25px;
    color: #b9c5d6;
}

@media(max-width: 700px) {
    header {
        flex-direction: column;
        gap: 10px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 10px;
    }

    nav a {
        margin: 0;
    }

    .home {
        flex-direction: column-reverse;
        text-align: center;
        padding-top: 55px;
    }

    .home h1 {
        font-size: 34px;
    }

    .profile {
        width: 190px;
        height: 190px;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">BENAK N.</div>
    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#sports">Sports</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="home" id="home">
    <div>
        <p>Hello, Welcome to my Portfolio</p>
        <h1>I'm <span>BENAK N</span></h1>
        <h3>Engineering Student</h3>
        <p>
            I am an enthusiastic engineering student
            passionate about learning new technologies,
            developing skills and participating in sports.
        </p>
        <a href="#about" class="btn">Explore My Profile</a>
    </div>

    <img src="BENAK%20K%20(1).JPEG"
     alt="BENAK N"
     class="profile-img">

<section id="about">
    <h2 class="heading">About Me</h2>
    <div class="card">
        <p>
            Hello! I am BENAK N, an engineering student.
            I am interested in technology, learning new skills
            and improving my knowledge. I also enjoy playing
            Volleyball and Cricket. I believe in teamwork,
            dedication and continuous improvement.
        </p>
    </div>
</section>

<section id="education">
    <h2 class="heading">Education</h2>
    <div class="card">
        <h3>Engineering</h3>
        <p>Currently pursuing 1st Year Engineering.</p>
        <p>College: Add your college name here.</p>
    </div>
</section>

<section id="skills">
    <h2 class="heading">My Skills</h2>
    <div class="grid">
        <div class="skill">Python Programming</div>
        <div class="skill">HTML</div>
        <div class="skill">CSS</div>
        <div class="skill">Communication</div>
        <div class="skill">Teamwork</div>
        <div class="skill">Problem Solving</div>
    </div>
</section>

<section id="sports">
    <h2 class="heading">Sports & Achievements</h2>
    <div class="grid">
        <div class="card">
            <h3>Volleyball</h3>
            <p>Intercollege Winner</p>
        </div>
        <div class="card">
            <h3>Cricket</h3>
            <p>Intercollege Winner</p>
        </div>
        <div class="card">
            <h3>Sporting Activities</h3>
            <p>Passionate about sports, teamwork and discipline.</p>
        </div>
    </div>
</section>

<section id="projects">
    <h2 class="heading">My Projects</h2>
    <div class="card">
        <h3>My Portfolio Website</h3>
        <p>A personal website created using HTML and CSS.</p>
    </div>
</section>

<section id="contact">
    <h2 class="heading">Contact Me</h2>
    <div class="card">
        <p>Email:
            <a href="mailto:veeru.n65432@gmail.com">
            veeru.n65432@gmail.com</a>
        </p>
        <p>GitHub:
            <a href="https://github.com/-ui"
            target="_blank">Visit My GitHub</a>
        </p>
    </div>
</section>

<footer>
    <p>© 2026 BENAK N. All Rights Reserved.</p>
    <p>Designed with passion and dedication.</p>
</footer>

</body>
</html># index.html
