# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-4-bad.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-4-bad.s`
Negative test for SME2.1 single-vector `movaz` from ZA tiles. It combines wrong tile-bank qualifiers (`za0vh`, missing bank suffixes), width mismatches, illegal `w` selectors, out-of-range columns, and malformed operand counts. Study note: the file clarifies that each width maps to a different legal column range and ZA bank namespace.
