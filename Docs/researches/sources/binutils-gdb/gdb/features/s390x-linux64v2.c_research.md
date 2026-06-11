# Research: sources/binutils-gdb/gdb/features/s390x-linux64v2.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-linux64v2.c`
Generated `v2` S/390x Linux description adding both `last_break` and `system_call`. It is the richest non-TDB/non-vector S/390x profile in the subset. Integration role is a versioned core Linux contract before optional extension features are layered in other files. Risk is mixed-width handling again: `system_call` stays 32-bit on a 64-bit target.
