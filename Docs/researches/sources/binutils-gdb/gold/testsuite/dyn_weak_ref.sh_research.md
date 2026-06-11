# Research: sources/binutils-gdb/gold/testsuite/dyn_weak_ref.sh

Source group: `group-000447-e7df57b22008`
Grouped report: `Docs/researches/groups/group-000447-e7df57b22008_research.md`

## `sources/binutils-gdb/gold/testsuite/dyn_weak_ref.sh`
Greps the symbol table to ensure `weak_ref` remains `WEAK UND` in the final output. It is a narrow regression against symbol-binding strengthening when dynamic and static weak references are both seen.
