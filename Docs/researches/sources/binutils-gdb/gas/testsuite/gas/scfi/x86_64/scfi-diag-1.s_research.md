# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-diag-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-diag-1.s`
Purpose: diagnostic testcase where `%rbp`-based CFA becomes untraceable after arithmetic on `%rbp`. Symbols/config: `foo`; standard frame, then `addq %rax,%rbp`, later `pop %rbp`. Dependencies/integration: SCFI should warn/error because CFA can no longer be recovered from FP. Risks/study: very clear unsupported-pattern example.
