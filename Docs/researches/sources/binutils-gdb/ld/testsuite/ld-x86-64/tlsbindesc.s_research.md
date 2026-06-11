# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsbindesc.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsbindesc.s`
Purpose: large descriptor-based TLS corpus using `@tlsdesc/@tlscall`, `_TLS_MODULE_BASE_`, IE/IE->LE patterns, extended registers, and hidden/local/global TLS data in `.tdata`. Integration role is exhaustive TLSDESC linker-relaxation stress test. Risk/study note: many instructions after the main function body are intentionally unreachable yet still valuable as relocation specimens.
