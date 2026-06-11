# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-addpcis.s

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/powerpc-addpcis.s`
Purpose: displaced-stepping test for PowerPC `addpcis`/`subpcis` and `lnia`. `main` computes PC-relative values into `r3`..`r9` and returns via `blr`. Integration role is verifying GDB reproduces PC-relative semantics when relocating these instructions. Risk/study note: comments indicate each register has an expected PC-derived value.
