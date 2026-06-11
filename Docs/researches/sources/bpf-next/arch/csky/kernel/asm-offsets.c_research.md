# Research: sources/bpf-next/arch/csky/kernel/asm-offsets.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/asm-offsets.c`
Generates assembly-visible offsets/constants for task, thread, thread_info, pt_regs, irq stats, and signals. `DEFINE()` output is consumed by hand-written assembly such as `entry.S` and context-switch code. Major risk: it assumes the visible C layouts exactly, and one suspicious point is `PT_R31` indexing `exregs[15]` even though UAPI `exregs` has 15 entries (`0..14`), worth checking against actual ABI intent.
