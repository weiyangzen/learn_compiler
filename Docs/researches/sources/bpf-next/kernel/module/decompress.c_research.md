# Research: sources/bpf-next/kernel/module/decompress.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/decompress.c`
- Purpose: in-kernel decompression path for compressed modules loaded via `finit_module(..., MODULE_INIT_COMPRESSED_FILE)`.
- Important symbols: page-array growth helpers `module_extend_max_pages()` and `module_get_next_page()`, per-format decompressors `module_gzip_decompress()`, `module_xz_decompress()`, `module_zstd_decompress()`, public `module_decompress()` and `module_decompress_cleanup()`, sysfs `compression` attribute.
- Configuration split: exactly one of `CONFIG_MODULE_COMPRESS_GZIP/XZ/ZSTD` selects the implementation and `MODULE_COMPRESSION` string.
- Dependencies/integration: fills `load_info.pages/hdr/len`; uses `vmap()` to expose decompressed pages as a contiguous module image for the normal loader in `main.c`; optionally records `compressed_len` for `CONFIG_MODULE_STATS`.
- Risks/study notes: decompression works page-by-page into highmem pages and trusts format-specific end-of-stream checks. Cleanup correctness is important because failures can happen after partial page allocation and mapping.
