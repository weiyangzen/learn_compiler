# Research: sources/binutils-gdb/sim/testsuite/bfin/c_interr_disable.S

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_disable.S`
- Purpose: verifies `CLI`/`STI` interrupt masking against the hardware timer.
- Key items: uses timer MMRs `TCNTL/TPERIOD/TCOUNT/TSCALE`, installs `THANDLE`, and tracks service count in `R7`.
- Integration/risk/study: timing is padded with many `NOP`s and `CSYNC`s, so the file assumes a specific cycle-visible timer model; it is a good regression for pending-interrupt release on `STI`.
