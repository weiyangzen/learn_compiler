# Research: sources/binutils-gdb/gold/testsuite/gc_comdat_test.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_comdat_test.sh`
Checks that certain strings/symbols do not appear in `gc_comdat_test.stdout`, proving kept COMDATs can still have garbage-collected members. It pairs with the two template files below and is specifically about COMDAT plus `--gc-sections` interaction.
