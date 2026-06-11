# Research: sources/elfutils/backends/s390_init.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/s390_init.c`
Purpose: initializes the s390 backend and switches certain behavior for 64-bit class. Important symbols: `s390_init`, generated reloc hooks, class-based choice of `s390x_core_note`, `frame_nregs = 32`, optional `normalize_pc` for 32-bit, `unwind`, and `sysvhash_entrysize` override for 64-bit. Integration role: central backend policy, especially for mixed s390/s390x quirks. Risk/study note: the comment says “based on arm_reloc.def”, which appears to be just a stale comment but is worth ignoring as nonfunctional noise.
