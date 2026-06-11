# Research: sources/binutils-gdb/gas/testsuite/gas/arm/relax_load_align.s

Source group: `group-000221-eb088915790f`
Grouped report: `Docs/researches/groups/group-000221-eb088915790f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/relax_load_align.s`
Two Thumb `ldr` literals separated from the pool label by `.align 2`, preceded by a large `adds` immediate. The comment states the historical failure: relaxation did not compensate for alignment and could prematurely widen the second load; this is therefore a targeted literal-load relaxation regression.
