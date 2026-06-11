# Research: sources/binutils-gdb/gold/testsuite/strong_ref_weak_def_1.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/strong_ref_weak_def_1.c`
- Purpose: executable/source side of strong-reference-to-weak-DSO-definition test.
- Symbols/deps: strong extern `weak_def()`, `main()` calls it. Integration: produces undefined reference whose binding should remain strong. Risk/study: runtime is irrelevant; link symbol metadata is the test target.
