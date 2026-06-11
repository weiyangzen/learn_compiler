# Research: sources/bpf-next/arch/riscv/kernel/asm-offsets.c

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/kernel/asm-offsets.c`
Generated-offset producer for assembly code. It emits offsets for task/thread/FPU state, `pt_regs`, suspend/hibernate, KVM host/guest context, stack frames, ftrace register frames, and selected SBI constants using `OFFSET`/`DEFINE`. Integration role is the canonical bridge from C struct layout to assembly; risk is layout drift, especially for entry, context switch, suspend, and KVM assembly consumers.
