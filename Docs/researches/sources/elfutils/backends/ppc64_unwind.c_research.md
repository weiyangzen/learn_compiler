# Research: sources/elfutils/backends/ppc64_unwind.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/ppc64_unwind.c`
Purpose: fallback PPC64 stack unwinder using the PowerPC backchain plus LR save area. Important symbols: `LR_REG 65`, `SP_REG 1`, `LR_OFFSET 16`, and `EBLHOOK(unwind)`. Integration role: reads previous SP from current SP, previous LR from `newSp + 16`, updates state, and treats upward-growing SP values as sanity; risk is fixed-layout dependence and the non-obvious use of register 65 for LR instead of 108.
