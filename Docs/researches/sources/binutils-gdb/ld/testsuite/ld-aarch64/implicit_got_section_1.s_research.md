# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/implicit_got_section_1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/implicit_got_section_1.s`
Single `.word _GLOBAL_OFFSET_TABLE_ - .` fixture. It tests whether referencing `_GLOBAL_OFFSET_TABLE_` implicitly creates or retains a GOT section. Integration role is linker section-synthesis behavior. Study note: extremely small but ABI-relevant.
