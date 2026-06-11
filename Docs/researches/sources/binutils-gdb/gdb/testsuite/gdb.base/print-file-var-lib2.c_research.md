# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/print-file-var-lib2.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/print-file-var-lib2.c`
Purpose: second library variant of the file-variable lookup test, differing only in symbol value and exported accessor. Key symbols: `ATTRIBUTE_VISIBILITY int this_version_id = 203` and `get_version_2()`. Dependencies/integration: same header/macro setup as `lib1`; can be linked directly or loaded via `dlopen` from `print-file-var-main.c`. Risks/study notes: duplicate symbol spelling across DSOs is the point; printed addresses let tests verify that GDB distinguishes distinct storage instances.
