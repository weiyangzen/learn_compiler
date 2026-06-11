# Research: sources/bpf-next/kernel/bpf/dispatcher.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/dispatcher.c`
- Purpose: manages a small direct-call dispatcher for BPF programs to avoid indirect-call/retpoline overhead.
- Important symbols: `bpf_dispatcher_find_prog/free`, `bpf_dispatcher_add_prog/remove_prog`, `arch_prepare_bpf_dispatcher()`, `bpf_dispatcher_prepare/update`, `bpf_dispatcher_change_prog()`.
- Configuration/details: dispatcher capacity is bounded by `BPF_DISPATCHER_MAX`; code images are double-buffered in two half-pages, flipping `image_off` between updates.
- Dependencies: arch-specific code generation via weak `arch_prepare_bpf_dispatcher()`, executable memory helpers, `static_call` update macro `__BPF_DISPATCHER_UPDATE`, RCU for safe image reuse.
- Integration role: clients ask to replace one program with another; the dispatcher updates its slot table, regenerates machine code, swaps the active target, then waits for preexisting callers to drain.
- Risks: if arch preparation or text copy fails, update silently aborts and the old dispatcher remains active. Reference counts on `struct bpf_prog` are managed per slot user count, so slot-sharing semantics matter.
- Study notes: the design is “slot table + generated branch fanout + RCU-protected double buffer”; read `bpf_dispatcher_update()` first.
