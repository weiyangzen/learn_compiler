# Research: sources/bpf-next/arch/riscv/include/asm/bug.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/bug.h`
Defines BUG/WARN trap encoding around `ebreak`, bug-table entry layout, and helpers like `GET_INSN_LENGTH()` for compressed vs 32-bit instruction decoding. Integration points are generic bug infrastructure and `asm.h`; the ABI-relevant detail is that bug table entries may store relative or absolute pointers depending on `CONFIG_GENERIC_BUG_RELATIVE_POINTERS`.
