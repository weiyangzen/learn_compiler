# Research: sources/binutils-gdb/gas/testsuite/gas/mips/tls-ill.s

Source group: `group-000261-ba8496208b12`
Grouped report: `Docs/researches/groups/group-000261-ba8496208b12_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/tls-ill.s`
Negative TLS-relocation test: under `.abicalls`, it emits unsupported `%dtprel/%tprel/%gottprel` combinations with `addiu`; integration is relocation-diagnostic coverage rather than TLS code generation.
