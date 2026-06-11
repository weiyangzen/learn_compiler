# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-cofi-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-cofi-1.s`
Purpose: x86-64 ginsn change-of-flow coverage, especially indirect control flow. Symbols/config: `foo`; `loop`, indirect `jmp/call`, `jecxz`, conditional jump, `notrack` prefix. Dependencies/integration: CFG/ginsn layer must not break on unsupported indirect edges or special prefixes. Risks/study: strong robustness file.
