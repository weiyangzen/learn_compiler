# Research: sources/bpf-next/arch/riscv/include/asm/jump_label.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/jump_label.h`
Defines static-branch inline assembly and jump table entry layout for RISC-V, with both nop- and jump-based forms. This is patching/tooling-sensitive infrastructure: emitted alignment, `.option norvc`, relative table entries, and key-address encoding must match runtime jump-label patching logic.
