# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlspic1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlspic1.s`
Purpose: broad 31-bit PIC TLS testcase spanning GD, GD->IE, GD->LE, LD, IE, and hidden/local permutations for `.tdata` symbols defined here plus hidden `.tbss` symbols from `tlspic2.s`. Important symbols: `sg*`, `sl*`, `sh*`, external hidden `sH*`; important relocations: `@tlsgd`, `@tlsldm`, `@dtpoff`, `@gotntpoff`, `:tls_*` annotations. Integration role: primary executable code body for the 31-bit PIC TLS suite. Risk: some arithmetic lines look intentionally odd (`la %r3,0(%r3,%r3)` etc.), so treat them as relocation vehicles, not sensible runtime code.
