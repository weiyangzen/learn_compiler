# Research: sources/elfutils/backends/s390_regs.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_regs.c`
Purpose: register-name/type mapping for s390 DWARF 0–65. Important symbols: `s390_register_info`, names for GPRs, FPRs with nontrivial numbering permutation, control registers `c*`, access registers `a*`, and `pswm`/`pswa`. Integration role: essential metadata for notes and displays. Risk is the unusual FPR remapping logic, which is correct-looking but easy to misread during debugging.
