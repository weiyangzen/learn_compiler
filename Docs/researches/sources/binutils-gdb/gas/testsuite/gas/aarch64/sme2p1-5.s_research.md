# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-5.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-5.s`
Positive SME2.1 test for `zero` over ZA `d`-element slices. It covers single-vector, double-vector, and quad-vector zeroing with no `vgx`, `vgx2`, and `vgx4`, across multiple legal row and column spans; this is parser/encoder coverage for the ZA slice-clear instruction family. Study note: only `.d` is exercised here, so the test is about slice geometry rather than width polymorphism.
