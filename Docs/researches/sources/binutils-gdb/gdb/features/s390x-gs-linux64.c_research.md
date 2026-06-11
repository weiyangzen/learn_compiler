# Research: sources/binutils-gdb/gdb/features/s390x-gs-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390x-gs-linux64.c`
Generated 64-bit S/390x Linux description with TDB, vector, GS, and GSBC features. It uses true 64-bit core regs, 32-bit access regs, 64-bit `orig_r2`, 64-bit `last_break`, and 32-bit `system_call`, then appends TDB/vector/guarded-storage features. Integration role is the richest S/390x profile in this subset. Risk is mixed-width Linux metadata: not every Linux pseudo-register is 64-bit even on a 64-bit target.
