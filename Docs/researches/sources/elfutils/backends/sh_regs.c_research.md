# Research: sources/elfutils/backends/sh_regs.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/sh_regs.c`
Purpose: names SH DWARF registers 0–103. Important symbols: `sh_register_info`, integer `r*`, system/control regs `pc`, `pr`, `sr`, `gbr`, `mach`, `macl`, `fpul`, `fpscr`, plus `fr*` and `xf*` FP banks. Integration role: shared metadata for displays and core-note decoding. Risk is sparse support with large gaps (e.g. 41–86 unused here), so consumers must tolerate unnamed register numbers.
