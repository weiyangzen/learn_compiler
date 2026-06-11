# Research: sources/binutils-gdb/ld/testsuite/ld-visium/imm_x_seg.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-visium/imm_x_seg.s`
Visium immediate-expression cross-section test. In `seg1`, it computes `bar-foo` with `moviq`; `bar` lives in `seg2`. Integration is linker handling of cross-section symbol differences inside immediates. Study note: section names rather than standard `.text/.data` make this a generic segment-arithmetic probe.
