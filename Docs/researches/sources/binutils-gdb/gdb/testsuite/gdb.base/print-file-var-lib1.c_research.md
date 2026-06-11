# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/print-file-var-lib1.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/print-file-var-lib1.c`
Purpose: first library in a file-static/global-variable qualification test, exporting one version of `this_version_id`. Key symbols: `ATTRIBUTE_VISIBILITY int this_version_id = 104` and `get_version_1()` printing both address and value. Dependencies/integration: includes `print-file-var.h` for visibility and `extern "C"` macros; pairs with `print-file-var-main.c` and the second library TU. Risks/study notes: same variable name across objects is intentional; visibility control is central to what GDB can resolve by file-qualified lookup.
