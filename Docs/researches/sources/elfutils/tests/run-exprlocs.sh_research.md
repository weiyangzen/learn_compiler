# Research: sources/elfutils/tests/run-exprlocs.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-exprlocs.sh`
- Purpose/integration: detailed golden dump of DWARF expression locations for a Fortran stride/pointer case tied to GCC bug 77589. It validates `exprloc`, `data_location`, `associated`, subrange bounds, and `byte_stride` expressions in a rich DIE tree.
- Risks/study notes: exact-text and producer-format sensitive, but this is one of the strongest semantic DWARF expression tests in the subset. The long expected output is effectively executable documentation for how complex location expressions should print.
