# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/branchh-elf.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/branchh-elf.s`
Purpose: H8/300H ELF branch/jump coverage with explicit short/long branch suffixes. Symbols/config: `.h8300h`; `bsr ...:8` and `bsr ...:16`, plus `@er0` and `@@16:8`. Dependencies/integration: validates width-qualified branch syntax in H mode. Risks/study: direct comparison with base and S variants shows how suffix qualification changes.
