# Research: sources/binutils-gdb/sim/testsuite/aarch64/fcvtl.s

Source group: `group-000642-84c5dd1d7721`
Grouped report: `Docs/researches/groups/group-000642-84c5dd1d7721_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/fcvtl.s`
Purpose: tests widening FP conversion instructions `fcvtl` and `fcvtl2` from `s` lanes to `d` lanes.

Important symbols/configuration:
- Data section stores raw IEEE-754 bit patterns for source floats and expected doubles.
- Verifies exact output bit patterns via lane extraction and integer compares.

Dependencies:
- Requires correct lane selection for lower vs upper halves and precise binary conversion.

Integration role:
- Regression for vector widening FP conversion.

Risks:
- Only four source values.
- Assumes exact bitwise results for representable inputs, which is appropriate here.

Study notes:
- Better oracle quality than sum-based vector tests because it checks exact IEEE encoding.
