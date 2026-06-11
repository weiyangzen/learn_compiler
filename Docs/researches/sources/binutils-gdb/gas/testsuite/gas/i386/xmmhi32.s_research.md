# Research: sources/binutils-gdb/gas/testsuite/gas/i386/xmmhi32.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/xmmhi32.s`
32-bit Intel-syntax test for high-numbered vector/mask registers under changing architecture flags. Label `xmm` hosts valid AVX/AVX-512 register uses first, then `.arch .noavx512f`, `.noavx`, and `.nosse` blocks that intentionally stress rejection/diagnostics for `xmm16+`, `ymm*`, `zmm*`, and `k0`. Integration is with architecture-feature gating and register-name acceptance. Risk: architecture-default changes could alter which lines are expected to fail.
