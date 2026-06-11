# Research: sources/elfutils/tests/funcretval_test_struct.c

Source group: `group-004722-96bb4756f4de`
Grouped report: `Docs/researches/groups/group-004722-96bb4756f4de_research.md`

## `sources/elfutils/tests/funcretval_test_struct.c`
Purpose: smaller fixture focused on common small-struct returns (`div_t`, `ldiv_t`, `point_t`, `dpoint_t`). Important symbols: noinline `div`, `ldiv`, `mkpt`, `dmkpt`, and `main` consuming returned structs so calls are preserved. Dependencies/integration: another targeted input for `funcretval.c`. Study note: this narrows attention to plain struct-return ABI cases without the complexity of vectors/HFAs.
