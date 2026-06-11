# Research: sources/binutils-gdb/gold/testsuite/strong_ref_weak_def.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/strong_ref_weak_def.sh`
- Purpose: checks that a non-weak reference to `weak_def` stays `GLOBAL UND`, not weakened because the DSO definition is weak.
- Deps/role: grep over symbol table dump. Risk/study: guards symbol-binding semantics across shared-library resolution.
