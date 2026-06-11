# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/bitops1.s

Source group: `group-000224-32dd175ab47f`
Grouped report: `Docs/researches/groups/group-000224-32dd175ab47f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/bitops1.s`
Purpose: base H8/300 bit-operation coverage for `band`, `bclr`, `biand`, and `bild`. Symbols/config: register, register-indirect, and absolute `:8` memory forms. Dependencies/integration: tests bit instruction parsing on the base ISA. Risks/study: memory-width/address-size expansion is left to the `h` and `s` variants.
