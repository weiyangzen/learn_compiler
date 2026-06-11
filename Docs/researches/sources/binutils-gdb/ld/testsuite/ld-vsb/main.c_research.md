# Research: sources/binutils-gdb/ld/testsuite/ld-vsb/main.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vsb/main.c`
Large shared-library visibility test harness. Depending on macros, it either does a GLIBC protected-symbol capability check or runs the full shared-library/interposition suite, printing results for variable/function visibility, weak hidden/protected cases, common symbols, protected undefineds, and optional protected data/function pointer identity checks. Dependencies are many `shlib_*` and `visibility_*` symbols from companion DSOs plus macro-driven variants (`HIDDEN_TEST`, `PROTECTED_TEST`, `WEAK_TEST`, etc.). Risk/study: the conditional structure is the test matrix; behavior differences come from build configuration, not alternate source files.
