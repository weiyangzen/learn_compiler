# Research: sources/binutils-gdb/gas/testsuite/gas/metag/tls.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/metag/tls.s`
MetaG TLS relocation syntax test. It exercises `@TLSGD`, `@TLSLDM`, `@TLSLDO`, `@TLSIE`, `@TLSIENONPIC`, and `@TLSLE` through `ADD/ADDT/GETD/MOVT`; integration role is validating GAS relocation parsing and emission for MetaG TLS models, with risk concentrated in paired `HI/LO` relocation matching and PIC vs non-PIC differences.
