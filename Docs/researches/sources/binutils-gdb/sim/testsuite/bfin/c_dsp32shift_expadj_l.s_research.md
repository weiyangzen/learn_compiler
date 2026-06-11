# Research: sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expadj_l.s

Source group: `group-000647-5ba4ba93aafc`
Grouped report: `Docs/researches/groups/group-000647-5ba4ba93aafc_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_dsp32shift_expadj_l.s`
Purpose: Similar `EXPADJ` coverage but for low-half source operands (`R?.L`). Important symbols: `EXPADJ( Rn.L , Rm.L )`, patterned inputs that separate sign/magnitude cases, and expectations that mostly collapse to tiny low-half exponents. Dependencies/integration: complements `expadj_h` so the simulator’s lane selection is validated explicitly. Risks/study notes: some checks preserve untouched upper halves while rewriting only `.L`, so partial-register write behavior is part of what is being tested.
