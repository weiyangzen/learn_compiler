# Research: sources/bpf-next/arch/riscv/include/asm/kprobes.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/kprobes.h`
Declares kprobe support state for RISC-V, including per-CPU control blocks, breakpoint/single-step handlers, and instruction-slot sizing. Integration depends on `asm/probes.h`; the key study note is `MAX_INSN_SIZE == 2`, reflecting support for up to two halfwords of relocated instruction material.
