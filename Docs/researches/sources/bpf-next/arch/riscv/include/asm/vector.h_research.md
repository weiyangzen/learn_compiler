# Research: sources/bpf-next/arch/riscv/include/asm/vector.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/vector.h`
Main RISC-V vector ISA state-management header. It defines feature detection (`has_vector`, `has_xtheadvector*`), status-bit manipulation helpers, CSR save/restore, full vector register save/restore/discard sequences for standard and T-Head encodings, preemptible-kernel-vector bookkeeping, context-switch integration, allocation/setup hooks, and no-op stubs when vector is absent. This is central to task state, traps, scheduler, and kernel-mode vector use; risks are high because it mixes ISA-version quirks, vendor extensions, lazy restore, and preemptible context ownership rules.
