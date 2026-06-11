# Research: sources/elfutils/backends/s390_cfi.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_cfi.c`
Purpose: default ABI CFI for s390/s390x. Important symbols: `s390_abi_cfi`, saved `r14`, `r6-r15`, and `f8-f15`, class-dependent data-alignment factor, `return_address_register = 14`. Integration role: baseline unwind rules for S/390. Risk is that CFA setup is assumed to come from each CIE and is not restated here.
