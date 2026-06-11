# Research: sources/binutils-gdb/gas/testsuite/gas/frv/fdpic.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/frv/fdpic.s`
Purpose: relocation test for FR-V FDPIC/GOT/function-descriptor syntax. Symbols/config: entry `foo`; reloc operators `gprel12`, `got12`, `gotlo/gothi`, `gotfuncdesc*`, `gotoff*`, `gotofffuncdesc*`; data symbols `bar`, `baz`; `.picptr funcdesc(foo)`. Dependencies/integration: validates relocation parsing and section placement across `.text`, `.rodata`, and `.sdata`. Risks/study: this is ABI-tooling-focused rather than instruction-focused.
