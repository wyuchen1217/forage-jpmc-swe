# JPMorgan Chase Software Engineering · Forage

Three exercises from the Forage simulation, collected here with their original Git histories. Each directory is an independent project with its own dependencies and data files.

| Exercise | Where to start | Focus |
| --- | --- | --- |
| [1 · Market data client](task-1/) | [Python client](task-1/client3.py) and [tests](task-1/client_test.py) | Read bid and ask quotes and calculate a price ratio. The original starter code still contains placeholders. |
| [2 · Live chart](task-2/) | [Graph component](task-2/src/Graph.tsx) | Send streaming quotes from a Python feed to a Perspective table in React. |
| [3 · Ratio alerts](task-3/) | [Data transformation](task-3/src/DataManipulator.ts) | Compute the ratio of two midpoint prices and flag values outside 0.95–1.05. |

## Source and history

The directories preserve the main branches of my forks of The Forage’s [Task 1](https://github.com/theforage/forage-jpmc-swe-task-1), [Task 2](https://github.com/theforage/forage-jpmc-swe-task-2) and [Task 3](https://github.com/theforage/forage-jpmc-swe-task-3) repositories. The original patches are included as archived files.

The upstream reference solutions are separate branches named `task-1/model-answer`, `task-2/model-answer` and `task-3/model-answer`. Each branch contains only its corresponding exercise.
