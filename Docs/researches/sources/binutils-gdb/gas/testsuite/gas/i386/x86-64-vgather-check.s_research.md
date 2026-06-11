# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vgather-check.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-vgather-check.s`
Shared test body for VGATHER operand validation: legacy `vgatherdps` cases with overlapping/aliasing vector operands, plus AVX-512 gather forms using `%zmm16/%ymm16`, `%k1`, and vector index registers of differing widths. Labels `vgather` and `avx512vgather` partition the scenarios; integration is with operand-consistency checks, especially destination/mask/index compatibility. Study note: this file is about legality rules more than encoding breadth, so it pairs naturally with the wrapper files above.
