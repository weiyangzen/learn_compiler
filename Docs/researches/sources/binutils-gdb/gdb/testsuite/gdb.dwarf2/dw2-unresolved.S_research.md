# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unresolved.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unresolved.S`
- Purpose: synthetic DWARF testcase for resolving a name collision between a local variable and an external variable named `var`.
- Important symbols/configuration: data symbols `var1` and global `var`; CU and `main` DIE; local variable `var` is incorrectly given `DW_OP_addr var1`; lexical block spanning `extern_block_start/end` contains an external variable DIE also named `var`.
- Dependencies/integration: depends on labels from `dw2-unresolved-main.c`; macro `SYMBOL` mirrors optional symbol prefixing.
- Risks/study notes: comments admit the local variable location is deliberately wrong but value-compatible; the real target is name/DIE resolution across scopes, not memory accuracy.
