# Research: sources/elfutils/backends/s390_corenote.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_corenote.c`
Purpose: shared s390/s390x Linux core-note mapping. Important config: `prstatus_regs` maps PSW mask/address, GPRs, and access registers; `fpregset_regs` reorders FPRs; extra items cover `orig_r2`, 32-bit high GPR halves, `last_break`, and `system_call`. Integration role: includes `linux-core-note.c` to decode several S/390-specific note types. Risk is layout complexity, especially the split handling of 32-bit high GPR halves that are exposed as separate items rather than merged registers.
