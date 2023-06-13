## User Routes:
-POST /api/users/signup: Create a new user account.
-POST /api/users/login: Authenticate a user and generate a session token.
GET /api/users/logout: Log out the current user.
## Dog Routes:
GET /api/dogs: Fetch all dogs associated with the logged-in user.
POST /api/dogs: Create a new dog profile for the logged-in user.
GET /api/dogs/:id: Fetch a specific dog's details.
PUT /api/dogs/:id: Update a specific dog's details.
DELETE /api/dogs/:id: Delete a specific dog's profile.
## Weight Entry Routes:
GET /api/dogs/:id/weights: Fetch all weight entries for a specific dog.
POST /api/dogs/:id/weights: Add a new weight entry for a specific dog.
PUT /api/dogs/:id/weights/:entryId: Update a specific weight entry for a dog.
DELETE /api/dogs/:id/weights/:entryId: Delete a specific weight entry for a dog.
## Meal Entry Routes:
GET /api/dogs/:id/meal-logs: Fetch all food logs for a specific dog.
POST /api/dogs/:id/meal-logs: Add a new food log for a specific dog.
PUT /api/dogs/:id/meal-logs/:logId: Update a specific food log for a dog.
DELETE /api/dogs/:id/meal-logs/:logId: Delete a specific food log for a dog.
## Calorie Goal Routes:
GET /api/dogs/:id/calorie-goal: Fetch the calorie goal for a specific dog.
POST /api/dogs/:id/calorie-goal: Set or update the calorie goal for a specific dog.