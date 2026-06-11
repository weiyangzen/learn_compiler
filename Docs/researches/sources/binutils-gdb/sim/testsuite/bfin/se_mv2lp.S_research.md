# Research: sources/binutils-gdb/sim/testsuite/bfin/se_mv2lp.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_mv2lp.S`
Purpose: loop-register mutation test that writes `LT0/LB0/LT1/LB1` inside active loop bodies to see whether loop hardware tolerates or reacts correctly to self-modification of loop bounds. It uses the standard reset/IVG15/user-code scaffold.

Important symbols/configuration: `USER_CODE` initializes `P0=5`, builds addresses for `L0T/L0B`, `L1T/L1B`, etc., then executes four loops. In `L0` and `L1`, it increments the loaded label addresses and writes them into `LTx/LBx` mid-loop; in `L2` and `L3`, it decrements the bottom address (`R1 += -2`) before storing it into `LBx`, creating more aggressive boundary changes. No `CHECKREG` follows; the test passes if execution reaches `dbg_pass`.

Dependencies: includes `mmrs.inc` and `symtable.inc` so label-to-address materialization via `LD32_LABEL` works. Data sections are mostly dummy memory and small stacks.

Integration role: simulator stress test for architecturally awkward loop-register writes during loop execution. It complements `LSETUP` tests by targeting manual `LT/LB` register updates.

Risks: final loop counts are not asserted, so only gross control-flow failures are caught. Mid-loop boundary mutation is exactly the sort of area where hardware/simulator behavior can be underspecified or implementation-defined.

Study notes: `L0/L1` mutate loop ends forward, while `L2/L3` mutate the bottom backward; that split is the important design of this file.
