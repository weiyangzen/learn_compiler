# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/info-macros.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/info-macros.c`
Self-including macro-state test. When `DEF_MACROS` is set, the file mutates `FOO` based on `ONE/TWO/THREE/FOUR`; otherwise `main` repeatedly defines/undefines flags and `#include`s itself to create macro history. Integration role is rich `info macro(s)` coverage; study note: behavior depends entirely on preprocessor state sequencing, not runtime.
