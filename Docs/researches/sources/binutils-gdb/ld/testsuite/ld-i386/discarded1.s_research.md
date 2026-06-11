# Research: sources/binutils-gdb/ld/testsuite/ld-i386/discarded1.s

Source group: `group-000500-f7538d6fa834`
Grouped report: `Docs/researches/groups/group-000500-f7538d6fa834_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-i386/discarded1.s`
Purpose: `_start` uses `x@GOT(%ecx)` in `divl`, and defines data symbol `x`. It is likely paired with a discarded-section scenario to ensure relocations into discarded GOT optimizations are safe.
