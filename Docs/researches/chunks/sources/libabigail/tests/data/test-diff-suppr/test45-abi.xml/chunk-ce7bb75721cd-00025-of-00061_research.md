## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial libabigail ABI XML corpus. It records exported symbols, type declarations, function signatures, object layouts, source paths, line numbers, ELF symbol IDs, language, and 64-bit address-size metadata for many C translation units, mostly Linux-kernel-style `lib/` code.

Important visible structure:
- Repeated `<abi-instr>` blocks identify compilation units such as `lib/scatterlist.c`, `lib/iov_iter.c`, `lib/kfifo.c`, `lib/rhashtable.c`, `lib/genalloc.c`, compression libraries, crypto helpers, CRC/hash code, zlib/lzo/lz4/zstd code, and math/string utilities.
- ABI entities include `<function-decl>`, `<var-decl>`, `<class-decl>`, `<typedef-decl>`, `<enum-decl>`, `<union-decl>`, `<array-type-def>`, `<pointer-type-def>`, `<qualified-type-def>`, and `<function-type>`.
- Many declarations reference `type-id-*` symbols defined elsewhere in the XML or earlier/later chunks. This chunk is not standalone.
- Global exported functions are tied to `elf-symbol-id`, for example `sg_alloc_table`, `iov_iter_init`, `__kfifo_alloc`, `rhashtable_init`, `aes_encrypt`, `crc32c`, `LZ4_decompress_safe`, and `zlib_deflate`.
- Struct layouts include sizes and bit offsets, which are ABI-relevant: examples include `sg_mapping_iter`, `__kfifo`, `rhashtable_iter`, `gen_pool`, `sha256_state`, `xxh32_state`, `xxh64_state`, `z_stream_s`, and internal zstd/LZ4 structures.

Dependencies and integration:
- The XML names source/header origins such as `include/linux/scatterlist.h`, `include/linux/kfifo.h`, `include/linux/rhashtable-types.h`, `include/linux/zstd.h`, `include/crypto/des.h`, and `include/linux/zlib.h`.
- It functions as test fixture data for ABI comparison/suppression behavior, not executable code.
- The file likely feeds libabigail test tooling that parses ABI IR and validates diff/suppression results against expected ABI shapes.

Risks:
- Because this is a partial chunk, type relationships cannot be fully resolved here.
- ABI tests are brittle by design: changing symbol names, parameter types, struct field order, field offsets, enum values, or exported variable declarations can affect expected diffs.
- Large generated XML fixtures are hard to review manually; small textual edits may unintentionally alter ABI semantics.

Study notes:
- Read each `<abi-instr>` as one compiled source unit.
- Track ABI identity through `elf-symbol-id`, not only source names.
- For data layout compatibility, focus on `size-in-bits` and `layout-offset-in-bits`.
- For callable ABI compatibility, focus on parameter order, referenced `type-id`s, return type, visibility, binding, and symbol IDs.
- This chunk starts mid-`bitmap.c` declarations and ends mid-`lib/zstd/compress.c`, so conclusions should stay limited to visible declarations.
