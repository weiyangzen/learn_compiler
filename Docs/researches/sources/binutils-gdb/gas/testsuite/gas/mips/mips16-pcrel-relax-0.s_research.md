# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-relax-0.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-pcrel-relax-0.s`
Small relax test for `la $2, 0f` with an optional `.align 2` controlled by `ifdef align`. Purpose is to verify that local-label PC-relative references relax correctly even when alignment changes code size.
