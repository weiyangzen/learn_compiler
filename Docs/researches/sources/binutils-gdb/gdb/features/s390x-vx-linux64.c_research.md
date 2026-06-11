# Research: sources/binutils-gdb/gdb/features/s390x-vx-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-vx-linux64.c`
Generated 64-bit S/390x Linux description with vectors but without TDB or guarded-storage. It creates the same vector types and registers as other VX-enabled files, appended after Linux system regs. Integration role is the vector-capable baseline for S/390x. Risk is again the partial/full vector register split and the fact that vector support changes register numbering for anything appended later.
