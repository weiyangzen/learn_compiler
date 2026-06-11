# Research: sources/binutils-gdb/gdbsupport/thread-pool.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/thread-pool.cc`
Purpose: implementation of the global worker-thread pool used by parallel utilities.

Key symbols: singleton `thread_pool::g_thread_pool = new thread_pool()`, `thread_count`, `set_thread_count`, `do_post_task`, `thread_function`; platform-specific `set_thread_name` helpers; detached worker threads; optional alternate signal stack in workers.

Dependencies/integration: gated by `CXX_STD_THREAD`; depends on `alt-stack.h`, `block-signals.h`, `<thread>`, mutex/condition variable machinery, and platform APIs for naming threads.

Risks/study notes: pool is intentionally leaked to avoid shutdown hangs with detached threads waiting on condition variables; tasks posted before sizing assert-fail; setting thread count smaller enqueues empty-optionals as termination sentinels.
