# Research: sources/binutils-gdb/gas/testsuite/gas/i386/sse2-16bit.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/sse2-16bit.s`
Switches to `.code16`, includes `sse2.s`, then adds a smaller set of SSE/SSE4-style forms in AT&T and Intel syntax; role is long tail 16-bit mode coverage for vector opcodes; risk is implicit address-size quirks in 16-bit mode.
