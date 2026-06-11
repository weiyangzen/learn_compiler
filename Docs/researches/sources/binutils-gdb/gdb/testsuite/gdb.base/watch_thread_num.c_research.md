# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/watch_thread_num.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/watch_thread_num.c`
Large pthread stress fixture with 15 threads, two barriers, a shared counter, and an endless post-join sleep in `main`. Key symbols are `shared_var`, `thread_function`, `loop`, and the barriers that synchronize startup so GDB can map watchpoint hits to thread numbers. Integration role is multithreaded watchpoint attribution; risks are scheduler timing and intentionally live-locking worker threads.
