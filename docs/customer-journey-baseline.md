# GATHER-001 - Time to First Task Baseline

## Summary
```
[Fill this in last. In 2–3 sentences, report the baseline, the
biggest friction you observed, and what you would investigate next.]
```

## Customer goal

Across five fresh-account runs, users reached their first saved task in an average of **41.4 seconds** and **5 clicks**, with a **100% success rate**. All six acceptance tests passed.

Creating a project is a required step before saving a first task. The next step is to see whether a first-time user can find the project creation controls on their own and test a short hint if they struggle.

## Test environment and method 

- Date - Dec 23, 2026
- App commit tested - e4bb874
- Browser and version - Google Chrome: 159.0.8154.113
- Device, OS, and viewport - 
- Timer  starts when registration is ready for interaction -
- Timer stops when the first task saves successfully -
- Use a fresh account for each run. Keep the environment consistent and count every click required to complete the journey.

## Customer journey

| Step | User goal | Required action | App feedback | Friction observed |
|---|---|---|---|---|
| Registration | Create an account and open the workspace. | Choose **Create Account**, enter a display name, email, and password, then submit. | The workspace opens after registration. | None recorded. |
| Project creation | Create a place for the first task. | Enter `Career` in **New project name** and click **+**. | `Career` appears in the workspace. | Creating a project is a required step before the user can add their first task. |
| First task saved | Save the first task in `Career`. | Click **New task**, enter `Practice LeetCode` in **Task title**, and click **Save task**. | `Practice LeetCode` appears in the `Career` task list. | None recorded during the successful runs. |

## Five baseline runs

| Run | Time in seconds | Clicks | Success or failure | Obstacles |
| --- | --------------: | -----: | ------------------ | --------- |
| 1   |              78 |      5 | Success            |           |
| 2   |              46 |      5 | Success            |           |
| 3   |              45 |      5 | Success            |           |
| 4   |              22 |      5 | Success            |           |
| 5   |              16 |      5 | Success            |           |
- Average time across susscessful runs - 41.4
- Average clicks across successful runs - 5
- Success rate -100% [successful runs ÷ 5 × 100%] 

## Acceptance tests

| ID   | Scenario                          | Expected result                            | Actual result                                                                                                                                     | Status | Evidence |
| ---- | --------------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------ | -------- |
| TC01 | Register a new account            | Workspace opens                            | Click "Create Account",  fill the "Display name", "Email" and "Password". Lastly create account.                                                  | PASS   |          |
| TC02 | Create project `Career`           | Project appears                            | Type in the "New project name" and the "+" symbol.                                                                                                | PASS   |          |
| TC03 | Create task `Practice LeetCode`   | Task saves                                 | Click "New task" and type in the "Task title", also you can choose to fill the "Description", "Due date" and "Priority". Lastly Click "Save task" | PASS   |          |
| TC04 | Submit an empty task title        | Submission is rejected with clear feedback | It won't allow you to create the task and pop out the signal that "please fill this form"                                                         | PASS   |          |
| TC05 | Refresh the page                  | Saved task remains visible                 | After refresh, every thing are still there                                                                                                        | PASS   |          |
| TC06 | Complete the journey at 390 × 844 | Essential controls are visible             | It works as usually                                                                                                                               | PASS   |          |

## Customer pain points and potential improvements

- **What I observed** — All five runs succeeded. To add a first task, I first had to create a project using the **New project name** field and the **+** button.
- **Why it matters to a new user** — A first-time user could overlook the project creation controls and be unsure how to add their first task.
- **What I would investigate next** — Watch a first-time user try to add a task without guidance. If they struggle to find the project controls, try adding a hint to the empty workspace: “Create a project to add your first task.”