# Research: sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rtn_lsmmrj_mvp.S

Source group: `group-000653-dfe520320513`
Grouped report: `Docs/researches/groups/group-000653-dfe520320513_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_seq_wb_rtn_lsmmrj_mvp.S`
This is the same overall sequencer/writeback stress pattern as the RTI variant, but it specifically exercises `RTN` behavior by routing `RAISE 2` through `NHANDLE` and returning with `RTN` instead of `RTI`. Important symbols/configuration are again the boot EVT initialization, `BEGIN`’s push/pop multiple sequences, the `DATA` table used for post-interrupt loads, and the final `I0`-`I3` checks proving handler side effects accumulated as expected. Integration role is as a near-A/B variant of the RTI test, isolating return-semantics differences; the main risk is that the visible code after `RTN` in `NHANDLE` is unreachable-by-design, so the file doubles as a pipeline-kill regression and is sensitive to simulator exactness.
