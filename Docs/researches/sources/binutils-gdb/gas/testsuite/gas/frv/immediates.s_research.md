# Research: sources/binutils-gdb/gas/testsuite/gas/frv/immediates.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/frv/immediates.s`
Purpose: regression for sign-extension handling of FR-V immediate expressions on 64-bit hosts. Symbols/config: `setlos #0xffffe000, gr3` and `sethi.p %hi(~(0x80000000 | 0x40000000)), gr4`. Dependencies/integration: exercises expression folding and host-width independence. Risks/study: no runtime meaning; this is purely about constant evaluation correctness.
