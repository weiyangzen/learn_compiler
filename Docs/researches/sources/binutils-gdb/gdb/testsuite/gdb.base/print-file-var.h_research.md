# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/print-file-var.h

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/print-file-var.h`
Purpose: small portability/config header shared by the print-file-var tests. Key symbols/config: `ATTRIBUTE_VISIBILITY` expands to `__attribute__((visibility("hidden")))` when `HIDDEN` is set, and `START_EXTERN_C` / `END_EXTERN_C` manage C linkage in C++. Dependencies/integration: included by all three print-file-var TUs to keep build variants uniform. Risks/study notes: this header drives whether identically named globals remain externally visible, which directly affects the debugger scenario under test.
