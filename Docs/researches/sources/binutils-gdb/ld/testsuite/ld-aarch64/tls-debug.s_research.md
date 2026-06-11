# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-debug.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-debug.s`
Debug-info TLS relocation fixture. In `.debug_info`, it emits `%dtprel(var)` and `%dtprel(var+1)` for TLS symbol `var` placed at offset 8. Integration role is ensuring TLS relocations inside debug sections are handled correctly. Study note: debug sections are non-alloc but still relocation-bearing.
