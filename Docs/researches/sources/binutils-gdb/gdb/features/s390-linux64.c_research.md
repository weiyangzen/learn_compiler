# Research: sources/binutils-gdb/gdb/features/s390-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-linux64.c`
Generated description for 31-bit Linux user code on a z/Architecture machine, using split high/low GPRs from `s390-core64.xml`. It adds only `orig_r2` on top of core64/access/FPR. Integration role is the minimal z/Architecture-backed 31-bit Linux layout. Risk comes from the potentially confusing filename: `linux64` here refers to machine mode backing the 31-bit user view, not a full 64-bit user ABI.
