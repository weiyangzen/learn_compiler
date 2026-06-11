# Research: sources/bpf-next/include/linux/closure.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/closure.h`
- Purpose: asynchronous reference-counted “closure” framework used to coordinate multi-step async work and parent/child completion chaining.
- Important symbols/configuration: `struct closure` combines embedded work item state, parent pointer, atomic remaining count, debug metadata, and optional continuation function; `closure_get()/put()`, `closure_sync()`, `continue_at()`, `closure_return()`, and `closure_call()` are the core control-flow primitives; `struct closure_waitlist` plus `closure_wait_event*` macros support event-driven waiting.
- Dependencies: workqueues, llist, scheduler headers, atomics, and optional `CONFIG_DEBUG_CLOSURES`.
- Integration role: provides a kernel-internal async orchestration pattern that mixes synchronous waiting and deferred continuation while preserving ownership/refcount rules.
- Risks: this API is subtle. The comments explicitly warn that `continue_at()` must be followed by immediate return; reference ownership changes across continuations; the state bits piggyback on the refcount word; misuse can cause races or use-after-free.
- Study notes: the extensive header comment is essential reading. The model is closer to a stackless async state machine than a conventional closure in language-runtime terms.
