# Research: sources/binutils-gdb/gdb/features/s390-linux32.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-linux32.c`
Generated minimal 31-bit Linux ESA/390 target description. It includes core32 regs, access regs, FPRs, and a small Linux feature exposing only `orig_r2`. Integration role is the baseline Linux S/390 user-space register ABI for GDB. Risk is compatibility drift as later variants add more Linux pseudo-registers; this baseline must remain stable for older kernels/stubs.
