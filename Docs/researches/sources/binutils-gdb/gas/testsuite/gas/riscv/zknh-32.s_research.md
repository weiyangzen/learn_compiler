# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zknh-32.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zknh-32.s`
Purpose: positive RV32 crypto hash test mixing SHA-256 and split SHA-512 helper instructions. Symbols/config: `target`; includes `sha256*` unary ops plus `sha512sig*h/l` and `sha512sum*r` ternary ops. Dependencies/integration: tests width-specific opcode selection for `Zknh`. Risks/study: useful because RV32 and RV64 SHA-512 syntax differ.
