# Student Feedback Analysis (Task 3)

## Overview
This project analyzes student feedback survey responses for a college course/event.  
The goal is to understand student satisfaction and generate visual insights using Python.

## Dataset
- File: `student_feedback.csv`
- Columns:
  - student id
  - Well versed with the subject
  - Explains concepts in an understandable way
  - Use of presentations
  - Degree of difficulty of assignments
  - Solves doubts willingly
  - Structuring of the course
  - Provide support for students going above and beyond
  - Course recommendation based on relevance

## Tools & Libraries Used
- Python
- Pandas
- Matplotlib
- Google Colab

## Steps Performed
1. Uploaded and loaded the CSV file in Google Colab
2. Removed unnecessary columns (`Unnamed` column)
3. Converted all feedback columns to numeric
4. Calculated average ratings for each feedback question
5. Created visualizations:
   ![Uploading WhatsApp Image 2026-01-16 at 21.36.32.jpeg…]()
   - Bar chart
     ![WhatsApp Image 2026-01-16 at 21 12 58](https://github.com/user-attachments/assets/f3ebf9d5-a1a3-4d09-910f-0d48676782ed)
   - Horizontal bar chart
   - ![WhatsApp Image 2026-01-16 at 21 34 27](https://github.com/user-attachments/assets/7f203c0a-18de-4cf5-b59e-934aa27400e2)
   - Pie chart
   - ![WhatsApp Image 2026-01-16 at 21 35 23](https://github.com/user-attachments/assets/26035c79-16dd-4f13-a32b-237656ba3807)
   - ![WhatsApp Image 2026-01-16 at 21 35 56](https://github.com/user-attachments/assets/c4dffcf2-5655-4cbd-a0ba-2cb848f743e5)


7. Derived insights based on student feedback

## Insights
- Students rated "explains concepts" and "subject knowledge" highly.
- Assignment difficulty received moderate feedback.
- Course structure and extra support were appreciated.
- Overall course recommendation score is positive.

## File Structure
- `student_feedback.csv` → raw dataset
- `Task3_Student_Feedback.ipynb` → Colab notebook with analysis & charts
- `README.md` → project overview and instructions
