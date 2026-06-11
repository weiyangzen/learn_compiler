# Research: sources/binutils-gdb/gold/testsuite/arm_target2_got_rel.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/arm_target2_got_rel.sh`
Checks `--target2=got-rel`, verifying both transformed `.text` values and the `.got` entry holding `foo`. This is the most integration-heavy `target2` script because it reasons about two sections and GOT placement.
