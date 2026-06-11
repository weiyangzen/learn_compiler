# Research: sources/binutils-gdb/sim/testsuite/bfin/c_mmr_ppopm_illegal_adr.S

Source group: `group-000651-4d43c470ee5b`
Grouped report: `Docs/researches/groups/group-000651-4d43c470ee5b_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_mmr_ppopm_illegal_adr.S`
Similar to the prior file, but uses multi-register stack forms like `[ -- SP ] = ( R7:7 )` and `[ -- SP ] = ( R7:6 )` before the illegal halfword. That widens coverage from single-register push/pop semantics to packed push/popm encoding around exception restart. Main risk is that the exact stack layout is implicit; the file validates it by reading back only a sentinel register value.
