# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p3-bad.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2p3-bad.s`
Negative test for SME2.3 additions `luti6` and `sqrshrn`. It rejects malformed source tuple shapes, wrong index grouping, bad lookup-span lengths, illegal table-register usage, and out-of-range narrowing immediates. Study note: `luti6` adds another lookup geometry, and this file shows its stricter source-group requirements versus `luti2/4`.
