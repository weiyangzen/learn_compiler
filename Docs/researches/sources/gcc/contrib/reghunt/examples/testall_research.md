# Research: sources/gcc/contrib/reghunt/examples/testall

## Purpose
Processes a queue file of `hunt` or `test` jobs and runs multiple regression hunts or targeted test batches sequentially.

## Important APIs/Data Structures
The queue file is the central data structure, with each line containing an action (`hunt` or `test`) and a bug ID. The script sources `../gcc-svn-env` for helper paths such as `REG_CLEANUP` and `REG_STOP`.

## Control Flow
After validation, the script loops through the queue file, stops cleanly if a stop file appears, removes the just-read line from the queue, and dispatches to either `reg-hunt <id>.config` or `reg-test <id>.config`, logging each run to `<id>.log`.

## Dependencies
Requires shell tools, the environment file, and the `reg-hunt`/`reg-test` commands plus matching config files for each ID.

## Integration Points
Acts as a simple long-running queue manager for the `reghunt` ecosystem, allowing new work items to be appended while it runs.

## Risks
Queue management is file-based and non-atomic, so concurrent writers can race. The script also mutates the queue destructively by deleting processed lines.

## Test/Build Signals
Per-bug log files and echoed summaries such as the last line of each hunt log are the primary signals.
