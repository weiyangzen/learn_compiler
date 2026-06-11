# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-2b.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-2b.s`
Purpose: reruns `x86-64-optimize-2.s` under `.arch .avx512vl`. Important items: `.include "x86-64-optimize-2.s"`. Dependencies: include file and AVX512VL feature gate. Integration role: mode-dependent optimization selection. Risks/study notes: behavior is mostly inherited; the arch line is the real variable.
