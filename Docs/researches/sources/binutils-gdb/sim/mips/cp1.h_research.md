# Research: sources/binutils-gdb/sim/mips/cp1.h

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/cp1.h`
- Purpose: declares CP1/FCSR bit layout, helper macros for condition codes and rounding mode, and flag indices used by the MIPS FPU implementation.
- Important symbols/configuration: masks/shifts for `FCSR` fields, `SETFCC`/`GETFCC`, `GETFS`, exception bit indices (`IR`..`UO`), and rounding modes (`FP_RM_*`).
- Dependencies/integration: consumed by `cp1.c` and other MIPS simulator code that manipulates floating-point status/control.
- Risks/study notes: FCC bit numbering includes a hole, hidden behind `fcsr_FCC_bit`; any mismatch with architectural spec would corrupt condition-code behavior across compare instructions.
