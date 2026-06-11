# Research: sources/binutils-gdb/gdb/features/s390-vx-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-vx-linux64.c`
Generated 31-bit-on-z/Architecture Linux target with vector extension but without TDB or guarded-storage. Important symbols are the same pattern as other generated files; important content is the `vec128` union and vector register bank appended after Linux system registers. Integration role is the vector-capable but non-trace baseline for this architecture mode. Risk is that vector-capable and non-vector descriptions have different trailing register numbers, so tool selection must be exact.
