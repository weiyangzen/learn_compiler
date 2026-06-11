# Research: sources/binutils-gdb/gdbsupport/event-loop.cc

Source group: `group-000414-e328016504ee`
Grouped report: `Docs/researches/groups/group-000414-e328016504ee_research.md`

## `sources/binutils-gdb/gdbsupport/event-loop.cc`
Implements GDB’s fd/timer/async event loop with global notifier/timer state, `poll`/`select` dual backend, round-robin fairness, and one-handler-per-iteration processing to tolerate handler-side mutation. Key symbols are `gdb_do_one_event`, `add_file_handler`, `delete_file_handler`, `create_timer`, `delete_timer`, `gdb_wait_for_event`, and `poll_timers`; risks are global mutability, no thread-safety, approximate fairness, and many external dependencies (`flush_streams`, async handler hooks, debug printing, platform feature macros).
