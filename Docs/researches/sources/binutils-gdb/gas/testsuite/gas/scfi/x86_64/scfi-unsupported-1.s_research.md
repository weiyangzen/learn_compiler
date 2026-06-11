# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-1.s`
Purpose: unsupported-mode testcase for SCFI under `--32` or `--x32`. Symbols/config: tiny function with `pushq %rbp` and `ret`. Dependencies/integration: SCFI gating by ABI/mode rather than instruction content. Risks/study: configuration guard.
