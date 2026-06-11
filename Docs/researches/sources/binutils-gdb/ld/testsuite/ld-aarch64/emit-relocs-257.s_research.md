# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-257.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-257.s`
Mixed data/text relocation emitter using `.word/.xword/.hword` references to `tempy*`. It exercises absolute data relocations while keeping some unrelated instructions for section content. Integration role is relocation-table shape testing. Risk/study: addends like `tempy3+8` check nonzero offsets.
