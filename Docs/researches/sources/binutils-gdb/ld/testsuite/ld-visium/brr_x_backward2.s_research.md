# Research: sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_backward2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-visium/brr_x_backward2.s`
Visium branch-range consumer with a large `.rept 32767` gap, then `brr tr,L1` and `brr tr,L2`. Purpose is testing backward branch displacement limits/resolution across linked inputs. Integration depends on targets from the companion file. Risk/study: the repetition count is chosen to hit range boundaries.
