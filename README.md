# 2400033076-SkillEndSemExam
<!DOCTYPE html>
<html>
<body>

<h3>Paginated Student Records</h3>

<ul id="studentList"></ul>

<button id="prevBtn">Previous</button>
<button id="nextBtn">Next</button>

<script>
    const students = [
        "Student 1","Student 2","Student 3","Student 4","Student 5",
        "Student 6","Student 7","Student 8","Student 9","Student 10",
        "Student 11","Student 12","Student 13","Student 14","Student 15",
        "Student 16","Student 17","Student 18","Student 19","Student 20",
        "Student 21","Student 22","Student 23"
    ];

    let currentPage = 1;
    const recordsPerPage = 10;

    function displayStudents() {
        const startIndex = (currentPage - 1) * recordsPerPage;
        const endIndex = startIndex + recordsPerPage;

        const list = students.slice(startIndex, endIndex);

        document.getElementById("studentList").innerHTML =
            list.map(s => `<li>${s}</li>`).join("");

        updateButtons();
    }

    function updateButtons() {
        document.getElementById("prevBtn").disabled = (currentPage === 1);
        document.getElementById("nextBtn").disabled = 
            (currentPage * recordsPerPage >= students.length);
    }

    document.getElementById("prevBtn").onclick = function() {
        if (currentPage > 1) {
            currentPage--;
            displayStudents();
        }
    };

    document.getElementById("nextBtn").onclick = function() {
        if (currentPage * recordsPerPage < students.length) {
            currentPage++;
            displayStudents();
        }
    };

    displayStudents();
</script>

</body>
</html>
