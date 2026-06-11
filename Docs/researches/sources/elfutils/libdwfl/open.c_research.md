# Research: sources/elfutils/libdwfl/open.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/open.c`
- Purpose: centralize opening an ELF from fd or memory, including decompression, image-header skipping, kind validation, and fd-lifetime policy.
- Important symbols/config: `__libdw_open_file`, `__libdw_open_elf_memory`, `__libdw_open_elf`, `decompress`, `what_kind`, `libdw_open_elf`, `USE_BZLIB`/`USE_LZMA`/`USE_ZSTD`.
- Dependencies: libelf internals (`Elf` fields like `start_offset`, `map_address`, `maximum_size`), decompressor wrappers, image-header parser, `__libdwfl_reset_sh_addr`.
- Integration role: choke point for practically every path that turns bytes into an `Elf *`; callers rely on it to hide compression and wrapper formats.
- Risks/study notes: manipulates libelf internals to fake sub-ELF opening after image-header detection, so this is tightly coupled to libelf implementation details; memory-backed opening explicitly does not support compressed-in-memory inputs.
