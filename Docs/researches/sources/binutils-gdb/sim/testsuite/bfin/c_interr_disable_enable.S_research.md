# Research: sources/binutils-gdb/sim/testsuite/bfin/c_interr_disable_enable.S

Source group: `group-000648-9420b9b062e3`
Grouped report: `Docs/researches/groups/group-000648-9420b9b062e3_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_disable_enable.S`
- Purpose: extends the previous timer-mask test to confirm re-enabled timer interrupts and a separate software `RAISE 7` both fire.
- Key items: `R7` counts timer hits in `THANDLE`, `P1` counts IVG7 hits, and the test reprograms `TCOUNT` after the first `STI`.
- Integration/risk/study: combines hardware timer latency with explicit software interrupt dispatch, so ordering assumptions are stronger than in `c_interr_disable.S`.
