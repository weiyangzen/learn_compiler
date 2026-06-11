# Research: sources/bpf-next/kernel/tracepoint.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/tracepoint.c`
- Purpose: central tracepoint probe registration/removal logic, including probe array management, static-key/static-call transitions, SRCU/RCU lifetime handling, and module tracepoint bookkeeping.
- Important symbols: `func_add()`/`func_remove()` rebuild probe arrays; `tracepoint_add_func()` / `tracepoint_remove_func()` manage state transitions; `release_probes()` frees old arrays via SRCU or tasks-trace RCU; module support is under `CONFIG_MODULES`.
- Dependencies/config: relies on tracepoint descriptors exported by linker sections, static keys/calls, `DEFINE_SRCU_FAST(tracepoint_srcu)`, and optional syscall-tracepoint support via `CONFIG_HAVE_SYSCALL_TRACEPOINTS`.
- Integration role: this is the core fanout manager all tracepoint users depend on; it keeps callsites fast when zero or one probe is registered and coordinates safe transitions as handlers change.
- Risks: transition logic is intricate, especially `TP_TRANSITION_SYNC_*` snapshots guarding 1↔0↔1 and N↔2↔1 cases; allocation failure during removal degrades to `tp_stub_func`, which is correct but subtle; module teardown correctness depends on notifier users unregistering probes in time.
- Study notes: focus on `nr_func_state()` and the state-specific branches in add/remove. They explain why tracepoints can optimize single-probe static calls without use-after-free races.
