# Research: sources/elfutils/backends/arm_corenote.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/arm_corenote.c`
Purpose: declares ARM Linux core-note register layouts, including GPR/CPSR, old FP regs, and extra `NT_ARM_VFP` notes. It then relies on `linux-core-note.c` for common note parsing.

Dependencies: ELF note constants, ABI offsets, and extra-note macros. Integration role: makes ARM core dumps readable with both integer and VFP state.

Risks/study notes: layout mixes 32-bit and 64-bit/96-bit register groups; offset mistakes are easy. `PRSTATUS_REGSET_ITEMS` exposes `orig_r0` separately from the main GPR range.
