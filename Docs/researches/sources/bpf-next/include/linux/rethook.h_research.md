# Research: sources/bpf-next/include/linux/rethook.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/rethook.h`
Purpose: return-hook infrastructure implementing a list-based shadow stack for function return interception. Important symbols are `struct rethook`, `struct rethook_node`, `rethook_handler_t`, pool management APIs (`rethook_alloc()`, `rethook_try_get()`, `rethook_recycle()`), hook installation helpers, trampoline helpers, and the `CONFIG_RETHOOK`-guarded `rethook_flush_task()`. Integration role is to support tracing/instrumentation features that need per-return callbacks without embedding state into call frames directly. Risks are architectural and concurrency-heavy: trampoline address identity, RCU-delayed freeing, and arch-specific preparation/fixup code must all agree.
