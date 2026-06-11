# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-singlestep.S

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/thumb-singlestep.S`
Purpose: Thumb single-step testcase with a deliberately missing `.thumb_func` on `foo` to create an incorrect execution-mode transition scenario. `main` calls `foo` via `blx`; the risk under study is GDB’s state tracking across bad symbol-mode metadata.
