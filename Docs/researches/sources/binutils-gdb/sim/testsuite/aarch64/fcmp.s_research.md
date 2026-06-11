# Research: sources/binutils-gdb/sim/testsuite/aarch64/fcmp.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/fcmp.s`
Purpose: tests scalar FP compare instructions (`fcmp`, `fcmpe`) against zero and against another register for both single and double precision.

Important symbols/configuration:
- Covers zero, positive, negative, `+Inf`, `-Inf`, and equal/ordered comparisons.
- Uses conditional branches (`bne`, `blo`, `bpl`) as the oracle on FP flags.

Dependencies:
- Requires correct exception-free infinity generation via division by zero in the simulator.
- Depends on floating-point condition-code mapping to integer branches.

Integration role:
- Core FP condition-flag regression for the AArch64 simulator.

Risks:
- Comment notes NaN cases are missing until exception support exists.
- Heavy reuse of branches means failures localize poorly without stepping.

Study notes:
- Good reference for expected ordered-compare behavior on infinities.
