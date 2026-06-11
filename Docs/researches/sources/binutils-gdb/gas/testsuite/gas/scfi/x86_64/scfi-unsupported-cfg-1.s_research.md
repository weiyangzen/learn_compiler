# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-cfg-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-unsupported-cfg-1.s`
Purpose: unsupported CFG testcase with an indirect jump table. Symbols/config: `foo`; switch-like table `.L4` and indirect `jmp *%rax`, then multiple labeled cases. Dependencies/integration: SCFI currently refuses CFG construction with indirect jumps. Risks/study: comments explain future possible directive-assisted support.
