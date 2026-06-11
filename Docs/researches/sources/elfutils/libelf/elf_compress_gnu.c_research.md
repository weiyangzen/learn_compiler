# Research: sources/elfutils/libelf/elf_compress_gnu.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_compress_gnu.c`
- Purpose: supports legacy GNU-style `"ZLIB"` section compression format, separate from ELF `SHF_COMPRESSED`.
- Important symbols: `elf_compress_gnu`; the on-disk header is `"ZLIB"` plus an 8-byte big-endian uncompressed size; compression always delegates to zlib through `__libelf_compress`.
- Dependencies/integration: reuses `__libelf_decompress`, `__libelf_reset_rawdata`, `__libelf_data_type`; unlike standard ELF compression it does not set `SHF_COMPRESSED` or preserve explicit compression metadata beyond `sh_size`.
- Risks/study notes: detection is heuristic on inflate path; GNU-compressed sections cannot coexist with `SHF_ALLOC` or already-standard-compressed sections; alignment/type recovery on decompression is weaker than the standard ELF `Chdr` path.
