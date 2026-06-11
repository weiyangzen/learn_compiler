# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-multiarch.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-multiarch.c`
Purpose: standalone ELF/core-note rewriting utility for s390 multiarch tests, not an inferior program. Important symbols are `struct elfbuf`, `ELFBUF_*` macros, `elfbuf_handle_auxv`, `elfbuf_handle_note_segment`, and `elfbuf_handle_core_notes`; integration role is producing mutated core files by masking HWCAP and corrupting selected note types, with risks around unchecked `malloc/realloc/fread/fwrite` results and host-endianness assumptions while manually casting raw ELF buffers.
