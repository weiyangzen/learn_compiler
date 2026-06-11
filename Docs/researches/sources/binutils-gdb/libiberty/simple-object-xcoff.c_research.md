# Research: sources/binutils-gdb/libiberty/simple-object-xcoff.c

Source group: `group-000526-de8a07417ae4`
Grouped report: `Docs/researches/groups/group-000526-de8a07417ae4_research.md`

## `sources/binutils-gdb/libiberty/simple-object-xcoff.c`
- Purpose: XCOFF backend for AIX-style objects, including special discovery of `.go_export` data encoded as an XCOFF csect.
- Important symbols/config: XCOFF32/64 file and section headers, `external_syment`/`external_auxent`, magic constants `U802TOCMAGIC` and `U64_TOCMAGIC`, backend table `simple_object_xcoff_functions`; notable routines are `simple_object_xcoff_match`, `*_find_sections`, and `*_write_to_file`.
- Dependencies/integration: big-endian only, built on `simple-object-common.h`; `find_sections` can enumerate normal sections and then inspect the symbol table to synthesize a `.go_export` callback from csect metadata.
- Risks/study notes: writer logic looks fragile: `simple_object_xcoff_write_scnhdr` and `*_write_to_file` cast `sobj->data` to `simple_object_xcoff_read *` even though `start_write` stores attributes, and 64-bit setters in `write_scnhdr` are wired to 32-bit functions; like COFF, alignment rounding appears incorrect in the section-writing loop.
