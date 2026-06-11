# Research: sources/binutils-gdb/gold/workqueue-threads.cc

Source group: `group-000450-309a7da3b4a1`
Grouped report: `Docs/researches/groups/group-000450-309a7da3b4a1_research.md`

## `sources/binutils-gdb/gold/workqueue-threads.cc`
- Purpose: pthread-backed implementation of the threaded workqueue runtime, compiled only with `ENABLE_THREADS`.
- Important symbols/configuration: `Workqueue_thread` wraps detached `pthread_create`; `Workqueue_threader_threadpool::{set_thread_count, should_cancel_thread, process}` manage dynamic thread creation/cancellation.
- Dependencies: `pthread`, `gold-threads.h`, `workqueue.h`, `workqueue-internal.h`, and debug/error helpers from `gold.h`.
- Integration role: supplies the concrete threadpool used when `General_options::threads()` is enabled.
- Risks: detached threads self-delete, so shutdown/debugging is less deterministic; `threads_` is incremented in the create loop outside the threadpool lock, which is worth auditing under concurrent `set_thread_count` calls.
- Study notes: cancellation is cooperative; worker threads periodically ask `should_cancel_thread(thread_number)` through `Workqueue`.
