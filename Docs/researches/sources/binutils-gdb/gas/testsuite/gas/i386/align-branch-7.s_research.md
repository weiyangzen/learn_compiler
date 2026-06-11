# Research: sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-7.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/align-branch-7.s`
Backedge alignment test using `pcmpestrm` followed by `jo .L1`. The special instruction is long and SSE4.2-specific, so this file likely checks branch placement after atypical instruction encodings.
