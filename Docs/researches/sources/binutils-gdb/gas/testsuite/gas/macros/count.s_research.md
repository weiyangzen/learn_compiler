# Research: sources/binutils-gdb/gas/testsuite/gas/macros/count.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/macros/count.s`
Tests expansion counters `\@` and `\+` inside recursive macros `mac1` and `mac2`. Each macro prints counters and recurses until the argument reaches 1. Integration role is macro-expansion bookkeeping, especially nested invocation numbering.
