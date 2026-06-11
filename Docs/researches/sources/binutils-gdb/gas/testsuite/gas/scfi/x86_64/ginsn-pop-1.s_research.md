# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-pop-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-pop-1.s`
Purpose: x86-64 ginsn translation coverage for many `pop` forms. Symbols/config: `foo`; segment pops, `popfw`, memory destinations, symbol destination, and register pop. Dependencies/integration: translator must classify stack increments and restore-like pops without crashing on uncommon forms. Risks/study: broad stack-pop inventory.
