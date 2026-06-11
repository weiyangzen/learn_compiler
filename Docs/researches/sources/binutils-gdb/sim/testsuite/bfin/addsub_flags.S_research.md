# Research: sources/binutils-gdb/sim/testsuite/bfin/addsub_flags.S

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/addsub_flags.S`
Purpose: Checks which `ASTAT` bits are affected by dual ALU add/sub operations. Key items: `CHECKREG` against masks, scalar and accumulator variants of `r1=a0+a1, r3=a0-a1`, and saturated forms. Integration role: precise flag-side-effect documentation in executable form. Risks/study notes: valuable for differentiating affected bits (`AZ`, `AN`, `AC0`, `AC1`, `V`, `VS`) from unaffected `AV*`.
