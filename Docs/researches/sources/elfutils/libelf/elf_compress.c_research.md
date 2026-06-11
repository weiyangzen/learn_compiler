# Research: sources/elfutils/libelf/elf_compress.c

Source group: `group-004716-88a1ba6413a0`
Grouped report: `Docs/researches/groups/group-004716-88a1ba6413a0_research.md`

## `sources/elfutils/libelf/elf_compress.c`
- Purpose: implements modern ELF section compression/decompression using ELF `Chdr` headers, with zlib always and zstd conditionally available.
- Important symbols/config: `__libelf_compress`, `__libelf_decompress`, `__libelf_decompress_elf`, `__libelf_reset_rawdata`, `elf_compress`; build flags `USE_ZSTD`/`USE_ZSTD_COMPRESS`; zlib uses streaming `deflate`/`inflate`, zstd uses `ZSTD_*Ctx`.
- Dependencies/integration: works on section `Elf_Data` streams via `elf_getdata`, `gelf_getehdr`, `gelf_getchdr`, `gelf_xlatetof`, `__libelf_data_type`; updates `sh_size`, `sh_addralign`, `SHF_COMPRESSED`, rawdata/data-list caches, and `zdata_base`.
- Risks/study notes: operation is forbidden for `SHF_ALLOC`, `SHT_NULL`, and `SHT_NOBITS`; compression may bail out with `(void *) -1` when not worth it; `__libelf_reset_rawdata` invalidates prior converted data structures and is a key state-reset point to understand.
