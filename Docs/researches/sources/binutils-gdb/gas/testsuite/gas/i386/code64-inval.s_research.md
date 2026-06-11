# Research: sources/binutils-gdb/gas/testsuite/gas/i386/code64-inval.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/code64-inval.s`
Purpose: wrapper that includes `code64.s`, presumably under a test harness expecting invalid use in the current target mode. The visible dependency is only `.include "code64.s"`, so the file’s role is to reuse the same source under a different assembler invocation context. Study note: behavior depends on external test configuration not shown here.
