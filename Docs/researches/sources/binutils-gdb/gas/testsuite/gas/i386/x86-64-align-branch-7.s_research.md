# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-7.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-align-branch-7.s`
Loop containing legacy `pcmpestrm` before `jo .L1`; role is alignment behavior when a long SSE4.2 instruction sits in front of a backward branch; risk is instruction-length effects on padding thresholds.
