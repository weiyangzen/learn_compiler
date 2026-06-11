# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/nodebug.c

Source group: `group-000373-d1ce6c966143`
Grouped report: `Docs/researches/groups/group-000373-d1ce6c966143_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/nodebug.c`
Rich non-`-g` fallback target with initialized/BSS globals, differently sized integers, a call chain `top -> middle -> inner`, heap-using `array_index`, float/double arithmetic functions, and K&R-style no-prototype variants. Integration role is testing what GDB can still infer without debug info, including argument passing and symbol fallback. Risk/study note: because there is no debug metadata, symbol/type conclusions depend heavily on minimal symbols and ABI heuristics.
