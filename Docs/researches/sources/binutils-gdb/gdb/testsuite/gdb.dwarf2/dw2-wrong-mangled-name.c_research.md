# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-wrong-mangled-name.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-wrong-mangled-name.c`
- Purpose: simple C source for tests around incorrect or mismatched mangled names in DWARF.
- Important symbols/configuration: `func_demangled_test()` with label `func_demangled_test_label`; `main()` with `main_label` returns its result.
- Dependencies/integration: any wrong-mangled-name behavior must be injected in debug info, since C symbols here are uncomplicated.
- Risks/study notes: useful as a clean baseline where source and linkage names should ordinarily match.
