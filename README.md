## Assignment Notes

### What I Would Test Next

If I had more time, I would add more boundary and validation tests, including invalid pagination parameters, invalid task statuses and priorities, empty or missing fields, duplicate assignments, and edge cases around due dates and completed tasks. I would also add tests for combinations of filtering and pagination and test the API behavior under multiple consecutive requests.

### What Surprised Me

One thing that surprised me was the pagination implementation, where page `1` started from the second page of results because the offset was calculated using `page * limit` instead of `(page - 1) * limit`. I also found that completing a task unexpectedly changed its priority to `medium`, even though completing a task should primarily change its status and completion timestamp. Writing tests helped identify these behaviors that were not obvious during normal usage.

### Questions Before Shipping to Production

Before shipping this API to production, I would clarify the validation rules for task creation and updates, the allowed values for status and priority, and whether tasks should be allowed to be reassigned. I would also confirm the expected behavior for invalid pagination parameters, overdue tasks, and whether completed tasks can be modified or deleted. Finally, I would ask about authentication, authorization, persistent database storage, error handling, logging, and API rate limiting requirements.

### Implementation Summary

* Added unit tests for the task service.
* Added integration tests for the API endpoints using Supertest.
* Added edge-case and error-handling tests.
* Identified and fixed the pagination offset bug.
* Added the `PATCH /tasks/:id/assign` endpoint.
* Added validation for the task assignee.
* Added tests for the task assignment functionality.
* Verified the implementation using Jest and coverage reporting.
