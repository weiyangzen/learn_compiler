# Research: sources/binutils-gdb/gdbsupport/thread-pool.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/thread-pool.h`
Purpose: public API for GDB’s singleton thread pool and future-returning task submission.

Key symbols: `thread_pool`, static `g_thread_pool`, `set_thread_count`, `thread_count`, overloaded `post_task` for `void` and `T` return types.

Dependencies/integration: depends on `cxx-thread.h` abstractions, `std::packaged_task`, `future`, mutex/queue types when threading is enabled.

Risks/study notes: when `CXX_STD_THREAD` is false, tasks run synchronously and futures are trivial; API shape hides that fallback, so callers should not assume parallelism.
