# Research: sources/bpf-next/kernel/trace/rethook.c

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/rethook.c`
- Purpose: core return-hook infrastructure using a per-task linked “shadow stack” of `rethook_node` objects and RCU-safe lifetime management.
- Important symbols: `rethook_alloc()`, `rethook_stop()`, `rethook_free()`, `rethook_try_get()`, `rethook_hook()`, `rethook_recycle()`, `rethook_find_ret_addr()`, and `rethook_trampoline_handler()`.
- Lifetime model: `struct rethook` owns an `objpool`; `rethook_alloc()` preallocates nodes and stores `data` plus an RCU-protected handler pointer. `rethook_stop()` nulls the handler so new acquisitions stop; `rethook_free()` defers pool destruction via `call_rcu()`.
- Hook flow: callers disable preemption, `rethook_try_get()` pops a free node if the hook is active and RCU is watching, `rethook_hook()` asks the arch layer to rewrite the return path and pushes the node onto `current->rethooks`.
- Return path: `rethook_trampoline_handler()` finds the original return address, restores `regs->ip`, runs handlers for all nodes matching the current frame, fixes architecture-specific stack state, unlinks the used nodes, and recycles them.
- Task cleanup: `rethook_flush_task()` drains leftover hooks from a dead task and recycles them so unfinished probed calls do not leak resources.
- Dependencies: RCU, lockless linked lists (`llist`), objpool, kprobe/no-probe annotations, arch hooks (`arch_rethook_prepare`, `arch_rethook_trampoline`, `arch_rethook_fixup_return`).
- Risks/study notes: correctness depends on frame matching and task execution state; `rethook_find_ret_addr()` only supports `current` or non-running tasks; trampoline failure is fatal (`BUG_ON(1)`), showing this is deep tracing/probing infrastructure.
