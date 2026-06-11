# Research: sources/binutils-gdb/ld/testsuite/ld-sh/tlsbinpic.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlsbinpic.s`
PIC/shared-style SH TLS stress test with both `.tdata` definitions and many relocation models. Key symbols are executable TLS vars (`sg*`, `sl*`, hidden `sh*`), GOT base setup via `_GLOBAL_OFFSET_TABLE_`, and calls through `__tls_get_addr@PLT` for `@TLSGD`/`@TLSLDM`, followed by `@DTPOFF`, `@GOTTPOFF` IE, and IE->LE relaxations. Integration role is comprehensive linker relaxation validation for SH PIC TLS. Risk/study: this file is dense but comments clearly separate each expected transformation class.
