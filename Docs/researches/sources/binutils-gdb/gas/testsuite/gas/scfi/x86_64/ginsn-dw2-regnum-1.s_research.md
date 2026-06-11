# Research: sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-dw2-regnum-1.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/scfi/x86_64/ginsn-dw2-regnum-1.s`
Purpose: ginsn API coverage for DWARF register-number mapping across x86 register aliases and widths. Symbols/config: `foo`; many byte/word/dword/qword register names, `spl`, `r8w`, RIP/EIP-relative forms, and SP/BP arithmetic. Dependencies/integration: register-class-to-DWARF mapping and x86 parser alias handling. Risks/study: great reference for register-name coverage; some names like `axl` look intentionally exotic for error-path testing.
