# Research: sources/binutils-gdb/gas/testsuite/gas/i386/xmmhi64.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/xmmhi64.s`
Minimal 64-bit counterpart to the previous file, checking that high vector registers like `xmm16`, `ymm16`, and `zmm16` are accepted in `.code64`. The single label `xmm` and three `vaddps` lines make it a smoke test for register namespace expansion in 64-bit mode. Coverage is intentionally thin.
