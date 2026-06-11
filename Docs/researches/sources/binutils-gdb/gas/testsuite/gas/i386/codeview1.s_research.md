# Research: sources/binutils-gdb/gas/testsuite/gas/i386/codeview1.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/codeview1.s`
Purpose: simple include test for CodeView/debug line handling around nested source text. `main` emits `int3`, includes `codeview2.s`, then emits another `int3`, so integration focus is preserving debug/file sequencing across includes. Dependency is explicit on `codeview2.s`.
