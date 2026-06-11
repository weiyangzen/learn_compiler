# Research: sources/bpf-next/lib/closure.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/closure.c`
- Purpose: asynchronous refcount/work-queue “closure” framework for chaining completion and wait semantics.
- Important symbols: ref transitions `closure_sub()`, `closure_put()`, waiting `closure_wait()`, wakeup `__closure_wake_up()`, sync helpers `__closure_sync()`, `closure_return_sync()`, `__closure_sync_timeout()`, plus debug support under `CONFIG_DEBUG_CLOSURES`.
- Dependencies/config: uses atomic counters with flag bits (`CLOSURE_WAITING`, `CLOSURE_RUNNING`, `CLOSURE_DESTRUCTOR`), llist waitqueues, work structs, debugfs.
- Integration role: lets subsystems model async operations with parent/child dependencies and deferred continuation callbacks.
- Risks: semantics are subtle because refcount and state flags share one atomic field; wrong flag transitions can leak or prematurely run destructors; debug build has strong BUG/WARN checks.
- Study notes: `closure_put_after_sub()` is the key state machine. Understand how zero refs either queue `cl->fn` again or run destructor/parent put.
