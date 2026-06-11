# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlsbinpic.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlsbinpic.s`
Purpose: 31-bit PIC/shared TLS stress test covering GD, LD, IE, and relaxed IE/LE transitions for shared globals `sG*`, executable globals `sg*`, locals `sl*`, and hidden symbols `sh*`. Important machinery: `.tdata` definitions, literal pool relocations `@tlsgd`, `@tlsldm`, `@dtpoff`, `@gotntpoff`, `__tls_get_offset@plt`, and `:tls_gdcall:` / `:tls_ldcall:` / `:tls_load:` annotations. Integration role: this is the producer side paired with executable-side consumers and dummy runtime. Risk: it is dense and relocation-driven; register reuse in comments vs code is worth double-checking when studying failures.
