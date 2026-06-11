# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sse-noavx.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse-noavx.s`
Lists SSE-family instructions that should not be AVX-promoted, mostly MMX/SSE, fences, and monitor/mwait; role is protecting conversion logic from overreach; risk is accidentally treating legacy-only instructions as VEX-capable.
