# Research: sources/binutils-gdb/gas/testsuite/gas/i386/inval-avx.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/inval-avx.s`
Purpose: negative AVX testcase for illegal memory widths and invalid operand classes on a few AVX mnemonics. Important symbols/config: `_start`, AT&T and Intel syntax sections, `vcvtpd2dq`, `vmovss`; integration role: checks operand validation after mnemonic recognition; risks/study notes: the `vmovss` lines are especially useful because they mix immediate/control/MMX/YMM illegal sources.
