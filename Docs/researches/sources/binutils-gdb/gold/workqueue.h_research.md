# Research: sources/binutils-gdb/gold/workqueue.h

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/workqueue.h`
- Purpose: public workqueue/task API used by the linker’s task graph.
- Important symbols/configuration: abstract `Task` interface (`is_runnable`, `locks`, `run`, `get_name`), convenience wrappers `Task_function_runner` and `Task_function`, and the `Workqueue` API (`queue`, `queue_soon`, `queue_next`, `process`, `set_thread_count`, `add_blocker`).
- Dependencies: `gold-threads.h`, `token.h`, and `std::string`.
- Integration role: defines how linker subsystems express units of work and dependency ordering without embedding thread logic directly.
- Risks: task lifetime is owned by the queue and `Task_function` owns both `runner_` and `blocker_`, so caller ownership must be clear; naming/debugging is lazy and non-essential.
- Study notes: `Task_function` is the simplest example of the model: wait on one blocker, then call a runner object, then self-clean on deletion.
