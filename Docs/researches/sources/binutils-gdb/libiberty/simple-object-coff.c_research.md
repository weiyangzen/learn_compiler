# Research: sources/binutils-gdb/libiberty/simple-object-coff.c

Source group: `group-000526-de8a07417ae4`
Grouped report: `Docs/researches/groups/group-000526-de8a07417ae4_research.md`

## `sources/binutils-gdb/libiberty/simple-object-coff.c`
- Purpose: COFF/PE object backend for the generic simple-object layer, including Microsoft BigObj support.
- Important symbols/config: on-disk structs `external_filehdr`, `external_filehdr_bigobj`, `external_scnhdr`, `external_syment`; state structs `simple_object_coff_read` and `simple_object_coff_attributes`; backend entry table `simple_object_coff_functions`; key operations are `simple_object_coff_match`, `*_find_sections`, and `*_write_to_file`.
- Dependencies/integration: relies on `simple-object-common.h` endian helpers and `simple-object.c` vtable dispatch; string-table lookups resolve long section names and writing emits minimal section/file symbols.
- Risks/study notes: BigObj detection is GUID-based and regular COFF matching rejects non-relocatable flags; section alignment in `simple_object_coff_write_to_file` appears wrong because `new_offset` is derived from `offset & mask` instead of rounding up `offset`, so padding may never be written; writer only emits a minimal symbol table, suitable for debug-container style output rather than full assembler fidelity.
