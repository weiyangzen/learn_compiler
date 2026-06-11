# Research: sources/binutils-gdb/gas/testsuite/gas/arc/bl.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/bl.s`
Purpose: positive call/branch-link mnemonic family coverage. Important symbols/config: `bl*` condition aliases, delayed/non-delayed forms, `nop_s` in delay slots. Dependencies: link-branch encoding and alias resolution. Integration role: tests call-like branch namespace separately from plain `b`. Risks/study: compare with `b.s` and `jl.s`.
