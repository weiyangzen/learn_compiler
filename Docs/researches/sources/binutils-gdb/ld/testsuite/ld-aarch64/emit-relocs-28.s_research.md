# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-28.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-28.s`
GOT page-low14 relocation fixture with `adrp _GLOBAL_OFFSET_TABLE_` and `ldr ... #:gotpage_lo14:global*`. Integration role is emission of GOT-page load relocations. Study note: these are distinct from `:got_lo12:` forms.
