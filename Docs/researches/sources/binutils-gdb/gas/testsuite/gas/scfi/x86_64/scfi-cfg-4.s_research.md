# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-4.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/scfi-cfg-4.s`
Purpose: SCFI CFG testcase with remembered state and a tail jump on one exit path. Symbols/config: `foo_handler`; saves `%rbx`, allocates stack, branches among `.L1/.L12/.L13`, and tail-jumps to `xstrdup`. Dependencies/integration: CFG plus CFI-state restoration across return and tail-call exits. Risks/study: good multi-exit real-world shape.
