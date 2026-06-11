# Research: sources/bpf-next/tools/sched_ext/scx_userland.h

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_userland.h`
- Purpose: tiny shared UAPI-like header for kernel/userspace queue payloads.
- Important symbols: `struct scx_userland_enqueued_task { pid, sum_exec_runtime, weight; }`.
- Dependencies: expects integer typedefs like `__s32`, `u64` from includers.
- Integration role: exact memory layout for queue map entries exchanged between BPF and userspace.
- Risks: any field/order change is an ABI break between the BPF object and userspace binary.
- Study notes: only the minimum scheduling state is exported; userspace recomputes vruntime from deltas.
