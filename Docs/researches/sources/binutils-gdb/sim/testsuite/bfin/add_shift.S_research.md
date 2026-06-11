# Research: sources/binutils-gdb/sim/testsuite/bfin/add_shift.S

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/add_shift.S`
Purpose: Regression for flags on `(dreg+dreg)<<1/<<2`. Key items: `CHECKREG` of `ASTAT` masks from `test.h`, plus a case where add overflows to zero before shift. Integration role: combined arithmetic/shift flag semantics. Risks/study notes: comments identify the exact ACP issue targeted.
