# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-3-bad.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p1-3-bad.s`
Negative test for SME2.1 `movaz` from ZA arrays to 2-register and 4-register vector groups. It breaks element-width matching, bank/index legality, `vgx2`/`vgx4` use, tuple size/alignment, and even basic operand syntax. Study note: because `movaz` has many near-miss spellings, these cases are important to stop accidental acceptance through loose parsing.
