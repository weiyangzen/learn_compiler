# Research: sources/binutils-gdb/sim/testsuite/bfin/se_oneins_zoff.S

Source group: `group-000658-0315e58c938e`
Grouped report: `Docs/researches/groups/group-000658-0315e58c938e_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/se_oneins_zoff.S`
Purpose: test one-instruction zero-offset hardware loops for both `LC0` and `LC1`, with varying instruction spacing before each `LSETUP`. It checks that `LSETUP(start,start)` forms work repeatedly.

Important symbols/configuration: `USER_CODE` loads words from a fixed data block via `P2`, then emits `LSETUP(LnT,LnT) LC0=P0` and `LSETUP(MnT,MnT) LC1=P0` where each loop body is exactly one `Rn += 5`. The inserted `NOP`s before successive setups vary the pipeline distance to the prior load.

Dependencies: simpler include set than most operating tests (`std.inc`, `selfcheck.inc`) but still uses explicit EVT/MMR constants and the full interrupt harness. The memory sections pin both data and stack to concrete addresses.

Integration role: specialized sequencer test for zero-offset loop encoding/execution, likely targeting corner cases where top and bottom are identical. It also lightly probes load-to-loop-setup timing.

Risks: there are no post-loop `CHECKREG` assertions, so wrong trip counts may go unnoticed unless they disrupt control flow. The file depends on correctly translated section-placement directives, and the comments warn about manual translation around `.space`.

Study notes: this is the simplest place in the set to study `LSETUP(x,x)` semantics; the loop body is intentionally minimal.
