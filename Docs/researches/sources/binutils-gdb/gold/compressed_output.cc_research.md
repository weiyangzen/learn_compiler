# Research: sources/binutils-gdb/gold/compressed_output.cc

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/compressed_output.cc`
- Purpose: compresses output debug sections, supports decompression of compressed input sections, and handles both GNU-style `.zdebug_*` and gABI `SHF_COMPRESSED` formats, with optional zstd support.
- Important symbols:
  - `zlib_compress`, `zstd_compress`: internal helpers allocating compressed buffers with room for a header.
  - `zlib_decompress`: inflates possibly concatenated zlib streams into caller-provided output memory.
  - `get_uncompressed_size`: reads the legacy `"ZLIB"` header and returns the stored original size.
  - `decompress_input_section`: detects gABI `SHF_COMPRESSED` headers or legacy `"ZLIB"` headers and decompresses accordingly.
  - `Output_compressed_section::set_final_data_size`: materializes postprocessed section data, selects compression mode from options, writes either `Chdr` or legacy header, adjusts section flags/name, and sets final size.
  - `Output_compressed_section::do_write`: emits either compressed data or fallback uncompressed bytes.
- Dependencies/configuration:
  - Depends on `zlib`, optional `zstd` via `HAVE_ZSTD`, and `parameters->options().compress_debug_sections()` / `optimize()`.
  - Uses target size/endianness to write ELF compression headers correctly.
- Integration role: this is the output-side implementation of debug section compression, and also provides reusable helpers for inflating compressed input sections directly into output buffers.
- Risks:
  - `Output_compressed_section` constructor does not initialize `data_`; later code assumes `data_ == NULL` on compression failure paths, so safe behavior depends on `Output_section` or allocator state not shown here.
  - Failure warning always says `zlib error`, even when compression mode was `zstd` or when compression is unavailable for another reason.
  - `zlib_decompress` rejects anything except exact `Z_STREAM_END` per chunk; malformed or unusual stream layouts may fail hard.
- Study notes: there are two output formats:
  - GNU legacy: prepend `"ZLIB"` + big-endian uncompressed size and rename `.debug_*` to `.zdebug_*`.
  - gABI/zstd: keep section name, set `SHF_COMPRESSED`, emit `Elf{32,64}_Chdr`.
