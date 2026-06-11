# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/prologue-include.c

Source group: `group-000374-69cf2b10ed00`
Grouped report: `Docs/researches/groups/group-000374-69cf2b10ed00_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/prologue-include.c`
Purpose: prologue/source-line mapping test that injects executable statements through a preprocessor include inside `main`. Key symbols: locals `i`, `j`, and the in-function `#include "prologue-include.h"`. Dependencies/integration: relies on the companion header to contribute source lines that GDB should attribute correctly. Risks/study notes: unusual include placement is the whole point; study it with preprocessed output in mind.
