# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512dq-rcig.s

Source group: `group-000244-4801be109d58`
Grouped report: `Docs/researches/groups/group-000244-4801be109d58_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512dq-rcig.s`
This file is much smaller and focused: it tests AVX-512DQ “RCIG” forms on x86-64, specifically instructions using immediate rounding/control fields and `{sae}` suppress-all-exceptions modifiers. It is aimed at parser and operand-order validation rather than broad mnemonic coverage.

The visible instruction set is `vrangepd/ps/sd/ss`, `vreducepd/ps/sd/ss`, and conversion ops `vcvttpd2qq`, `vcvttpd2uqq`, `vcvttps2qq`, `vcvttps2uqq`. Key configuration details are the use of immediates `0xab` and `123`, the `{sae}` modifier, full `zmm` forms for packed double/single ops, and scalar `xmm` forms for `sd/ss` instructions. The Intel syntax half is valuable because it shows the operand reordering around immediates and `{sae}` explicitly.

Dependencies are the AVX-512DQ-capable assembler parser and EVEX RC/SAE syntax support. Its integration role is specialized regression coverage for a syntax corner where modifier placement matters and Intel/AT&T forms differ noticeably.

The main risk area is operand-order fragility: these instructions combine immediates, multiple vector operands, and `{sae}`, so parser regressions are plausible even when simpler EVEX instructions still work. Study notes: this file is best read as a syntax/encoding matrix for RC/SAE-bearing instructions; unlike the BW/CD files, it is about modifier placement and operand grammar more than memory-form breadth.
