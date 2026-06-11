# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx-evex.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2avx-evex.s`
Forces `{evex}` on a very wide set of legacy vector instructions, including memory, register, immediate, and extract/insert forms; role is EVEX-promotion coverage for old SSE-family mnemonics; risk is accepting illegal EVEX attributes for instructions whose legacy semantics are narrower.
