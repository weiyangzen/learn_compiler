# Research: sources/binutils-gdb/gold/testsuite/final_layout.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/final_layout.sh`
Uses `awk` to assert relative order of symbols/functions in `final_layout.stdout`: `bar` before `baz` before `foo`, and `global_varb` before `global_vara` before `global_varc`. It is a positional-layout oracle rather than a semantic test.
