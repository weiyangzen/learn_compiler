# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-5-invalid.s

Source group: `group-000218-5789bca49476`
Grouped report: `Docs/researches/groups/group-000218-5789bca49476_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve2-sme2-5-invalid.s`
Negative tests for `sqcvtn`/`sqcvtun`, focusing on malformed source register pairs, wrong destination/source widths, and illegal `movprfx` use. The core parser risk is enforcing exact two-register consecutive source ranges and correct narrowing width relationships.
