# Research: sources/binutils-gdb/gdb/testsuite/gdb.trace/unavailable.cc

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.trace/unavailable.cc`
Purpose: large C++ target for partial/unavailable trace data display, including strings, inheritance, references, bitfields, large arrays, and overcollection regression cases. Important symbols: many globals (`g_const_string`, `g_structref`, `derived_*`, `virtual_partial`, `a/b/c`), `StructA`, `StructB`, `StructRef`, `local_test_func`, `reglocal_test_func`, `statlocal_test_func`, `globals_test_func`. Dependencies/role: initializes rich state, runs traceable functions, then clears memory so traceframe data differs from live data. Risks/study notes: comments explicitly call out overcollection hazards and reference/member-layout edge cases; this file is about debug-info semantics more than runtime behavior.
