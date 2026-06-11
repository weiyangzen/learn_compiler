# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/dt_textrel.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/dt_textrel.s`
Text-relocation stimulus with `.rodata` pointer `p` to common symbol `x`. It depends on the linker deciding that relocation against read-only data implies `DT_TEXTREL` or related diagnostics. Study note: the `.cpu` line just selects a generic capable architecture.
