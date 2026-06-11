# Research: sources/binutils-gdb/gdb/features/s390-gs-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-gs-linux64.c`
Generated 31-bit Linux-on-z/Architecture target with tracing, vector, and guarded-storage features. It composes split core regs, access regs, FPRs, Linux pseudo-registers (`orig_r2`, `last_break`, `system_call`), TDB trace regs, vector types/registers, and guarded-storage plus broadcast-control guarded-storage regs. Integration role is a high-feature S/390 runtime description for GDB. Risk is high register-layout sensitivity: feature additions advance numbering substantially, and `save-restore=0` semantics on `last_break` matter for debugger state preservation.
