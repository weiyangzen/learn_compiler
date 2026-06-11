# Research: sources/binutils-gdb/sim/testsuite/aarch64/tbnz.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/aarch64/tbnz.s`
Purpose: Verifies `tbnz`/`tbz` branch behavior at bit positions 0, 31, 32, and 63. Key items: carefully chosen masks and branch labels `.L1`-`.L8`, with immediate `fail` fallthroughs if the branch direction is wrong; depends on `testutils.inc`. Integration role: branch-decoder and bit-test coverage, especially around 32/64-bit edges. Risks/study notes: strong edge-condition test; any failure usually narrows directly to bit-index handling or inverted branch condition.
