# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/pcrel-protected.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pcrel-protected.s`
Protected-symbol PC-relative addressing test. It uses `adrp/add` against `protected_a`, `protected_b` (object), and `protected_c` (function), all marked `.protected`. Integration role is ensuring the linker treats protected definitions as locally bindable for PC-relative relocs. Study note: symbol type variation matters.
