# Research: sources/bpf-next/arch/riscv/include/asm/assembler.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/assembler.h`
Assembly-only helper layer for suspend context restore, a simple page copy loop, VDSO landing-pad emission, and ELF GNU property note emission for control-flow related features. It depends on `asm.h`, `asm-offsets.h`, and `csr.h`; study focus should be the low-level state-restore CSR/register ordering and the conditional VDSO property notes for ZICFILP/ZICFISS.
