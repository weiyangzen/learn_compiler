# Research: sources/binutils-gdb/gas/testsuite/gas/i386/prefix32.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/prefix32.s`
Purpose: 32-bit-focused prefix legality test, including `addr16`, `repe/repne` on scalar/vector ops, `bnd ret`, `data16` on SIMD, segment overrides, and architecture-specific HLE/NOTRACK/BND examples. Important symbols/config: labels `.Lrep_ret`, `.Ldata16`, `.Lsegment`, `.L386`, `.L286`; integration role: validates mode-dependent prefix semantics under explicit `.arch` transitions; risks/study notes: the `i386` vs `i286` sections isolate feature availability from generic prefix syntax.
