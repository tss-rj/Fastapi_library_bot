# 📘 FastAPI Library Project Documentation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Data Models](#data-models)
4. [API Endpoints](#api-endpoints)
5. [Installation & Run](#installation--run)
6. [Usage Examples](#usage-examples)
7. [Error Handling](#error-handling)
8. [Future Enhancements](#future-enhancements)
9. [License](#license)

---

## Project Overview

This project is a simple library management API built using FastAPI.  
It allows users to:

- View a compressed book catalog  
- Search books by keyword  
- Borrow books with rules (max 5 books per user, 14-day loan)

The project uses in-memory storage and is designed for learning and prototyping.

---

## Architecture

The application uses a single-file structure (`main.py`) with the following components:

- **FastAPI server** – handles HTTP requests  
- **Static data** – books and borrowing policy stored in code  
- **In-memory user storage** – dictionary for tracking borrowed books  

### Data Flow

Client Request → FastAPI Route → Business Logic → Response

---

## Data Models

### Book (Raw)

```json
{
  "id": 1,
  "title": "1984",
  "author": "George Orwell",
  "genre": "Dystopian",
  "summary": "A totalitarian regime controls everything."
}
```
### Book

```json
{
  "id": 1,
  "title": "1984",
  "keywords": ["1984", "george", "orwell", "dystopian", "..."],
  "short_summary": "A totalitarian regime controls everything...."
}
```
### Borrowing Policy 

```json
{
  "policy_summary": "Borrow up to 5 books at a time. Loan duration: 14 days. Late fee: $0.25 per day. ...",
  "rules": [
    "Borrow up to 5 books at a time.",
    "Loan duration: 14 days.",
    "Late fee: $0.25 per day."
  ]
}
```

### User Borrowed Data

```json
{
  "user_id": {
    "borrowed": [
      {"book_id": 4, "due_date": "2026-02-21"}
    ]
  }
}
```
## API Endpoints

|Endpoint	                 |     Method	          |            Description                      |
|------------------------- |----------------------|---------------------------------------------|
|/catalog/compressed	     |     GET              |         	 Returns compressed catalog       |
|/policy/compressed     	 |    GET	              |         Returns compressed borrowing policy |
|/search	                 |     POST	            |          Search books by keyword            |
|/borrow	                 |    POST	            |       Borrow a book                         |
|/user/{user_id}/borrowed  |	   GET	            |        Get borrowed books for a user        |

## Installation & Run

```bash
pip install fastapi uvicorn
uvicorn main:app --reload
```
API documentation
Visit:
http://127.0.0.1:8000/docs

## Usage Examples

Search Books
curl -X POST "http://127.0.0.1:8000/search" \
-H "Content-Type: application/json" \
-d '{"query": "fantasy"}'

Borrow a Book
curl -X POST "http://127.0.0.1:8000/borrow" \
-H "Content-Type: application/json" \
-d '{"user_id": "user1", "book_id": 4}'

Error Handling
Borrow limit reached
HTTP 400
{"detail": "Borrow limit reached (5 books)."}

Book not found
HTTP 404
{"detail": "Book not found"}

## Future Enhancements

Add database storage (SQLite / PostgreSQL)
Add user authentication
Add return and renewal functionality
Add book availability and inventory tracking

## License

This project is open-source and free to use.





