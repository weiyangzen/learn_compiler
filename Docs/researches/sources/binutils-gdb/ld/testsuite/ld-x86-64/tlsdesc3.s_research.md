# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsdesc3.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsdesc3.s`
Purpose: `_start` loads `foo@tlsdesc` with `movq` then calls `*foo@tlscall(%rax)`; defines TLS `foo` in `.tdata`. Integration role is variant TLSDESC operand-form test. Study note: unlike canonical `leaq`, this loads descriptor contents/address differently.
