# Research: sources/binutils-gdb/bfd/compress.c

Source group: `group-000093-9c67c965658b`
Grouped report: `Docs/researches/groups/group-000093-9c67c965658b_research.md`

## `sources/binutils-gdb/bfd/compress.c`
Purpose: generic compressed-section support in BFD, especially for debug sections. It supports zlib everywhere and zstd when configured, plus both GNU `.zdebug_*` and ELF `SHF_COMPRESSED` styles.

Important symbols and flows:
- Compression type enums and name mapping: `bfd_get_compression_algorithm`, `bfd_get_compression_algorithm_name`.
- Header handling: `bfd_update_compression_header`, `bfd_check_compression_header`, `bfd_get_compression_header_size`.
- Objcopy-style section conversion helpers: `bfd_convert_section_setup`, `bfd_convert_section_contents`.
- Core compression/decompression paths: `decompress_contents`, `bfd_compress_section_contents`, `bfd_get_full_section_contents`.
- Status/metadata probes: `bfd_is_section_compressed_info`, `bfd_is_section_compressed`, `bfd_init_section_decompress_status`, `bfd_init_section_compress_status`, `bfd_compress_section`.

Dependencies and integration:
- Uses `zlib.h` unconditionally and `zstd.h` under `HAVE_ZSTD`.
- Integrates with BFD section metadata (`compress_status`, `compressed_size`, `size`, `alignment_power`, `SEC_IN_MEMORY`) and ELF-specific flags/headers when `OBJ_MAYBE_ELF` is enabled.
- `coffgen.c` calls into this layer when handling debug sections during section creation.

Risks:
- Compression is deliberately skipped if output would not be smaller; callers must not assume requested compression changes representation.
- The code mutates section metadata during read/decompress flows; misuse of `compress_status`, `size`, or `rawsize` would easily desynchronize contents vs. header state.
- GNU `.zdebug_*` and ELF `SHF_COMPRESSED` formats are both supported, with different headers and rename rules.
- Some safety checks are present for insane sizes, corrupt headers, and zlib size representability, but compressed input remains a classic attack surface.

Study notes:
- The central idea is “logical contents are always uncompressed when handed to consumers”; compression is mostly an I/O/storage concern.
- `bfd_get_full_section_contents` is the main consumer-facing API: it hides compressed vs. uncompressed storage.
- Name conversion helpers are part of the public compressed-debug-section behavior, not just cosmetic renaming.
