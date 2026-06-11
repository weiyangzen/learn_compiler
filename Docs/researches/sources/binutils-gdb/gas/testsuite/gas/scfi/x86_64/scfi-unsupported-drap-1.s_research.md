# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-drap-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-drap-1.s`
Purpose: unsupported-pattern testcase for DRAP-style dynamic realigned argument pointer usage. Symbols/config: `drap_foo`; uses `%r10` as CFA base temporarily, aligns `%rsp`, pushes saved return address from `%r10`, later restores many regs. Dependencies/integration: SCFI cannot currently model alternate CFA base plus aligned-but-untraceable `%rsp`. Risks/study: comments detail both unsupported reasons.
