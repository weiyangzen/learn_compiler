# Research: sources/bpf-next/arch/arc/include/asm/unwind.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/unwind.h`
ARC DWARF unwinding interface under `CONFIG_ARC_DW2_UNWIND`. It defines register snapshots, `unwind_frame_info`, stack-bound macros, unwind-table APIs, and no-op stubs when unwind is disabled. Integration role is backtracing/modules/unwind metadata. Risk: frame-pointer and non-frame-pointer modes diverge, and many helpers are stubbed to zero when disabled.
