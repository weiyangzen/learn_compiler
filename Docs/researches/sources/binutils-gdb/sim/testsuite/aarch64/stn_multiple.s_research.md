# Research: sources/binutils-gdb/sim/testsuite/aarch64/stn_multiple.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/stn_multiple.s`
Purpose: Exercises AdvSIMD multiple-structure stores `st1`/`st2`/`st3`/`st4` with several element arrangements and writeback modes. Key items: `input`, zeroed `output`, vector loads into `q0`-`q3`, store sequences, reloads into `q4`-`q7`, reductions with `addv`, and compare-based validation; depends on `testutils.inc`. Integration role: covers store interleaving, addressing, and memory writeback semantics. Risks/study notes: validation uses reduced sums and selected lanes rather than byte-for-byte buffers, so some permutation bugs could escape if they preserve the tested aggregates.
