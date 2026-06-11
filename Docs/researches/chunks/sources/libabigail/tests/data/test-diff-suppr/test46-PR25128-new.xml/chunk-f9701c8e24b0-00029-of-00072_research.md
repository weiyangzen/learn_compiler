## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a libabigail ABI XML corpus, not executable code. It records exported ELF symbols, function signatures, type layouts, source paths, line numbers, and type graph IDs for an Android common-mainline kernel build. The filename marks it as the “new” side of a `test-diff-suppr` fixture, so its role is likely regression coverage for ABI diff suppression behavior.

Important visible content is organized as many `<abi-instr>` compilation units. It covers kernel library APIs including `kfifo`, `percpu_ref`, `rhashtable`, refcounting, errseq, generic radix trees, string helpers, hexdump, numeric parsers, math helpers, crypto primitives, PCI/devres I/O mapping, CRC/hash helpers, memory pool allocation, zlib, Reed-Solomon, LZO, LZ4, and the beginning of Zstd compression state.

ABI-sensitive symbols and layouts include:

- `struct __kfifo`: `in`, `out`, `mask`, `esize`, `data`, with exported `__kfifo_*` normal, record, user-copy, and DMA helpers.
- `rhashtable_iter`, `rhlist_head`, `rhashtable_walker`, `rhltable`, plus exported walk/init/destroy/nested-bucket APIs.
- Refcount/percpu lifecycle APIs such as `percpu_ref_init`, `percpu_ref_kill_and_confirm`, `refcount_*_checked`, and lock-coupled decrement helpers.
- Crypto context structs: `crypto_aes_ctx`, `arc4_ctx`, `des_ctx`, `des3_ede_ctx`, `sha256_state`, with exported encrypt/decrypt/update/final/key expansion APIs.
- Compression ABI structs and streams: `z_stream_s`, `LZ4_stream_t`, `LZ4_streamDecode_t`, and partial `ZSTD_CCtx_s`.
- Hash/checksum globals and APIs: `hex_asc`, `crc_ccitt_table`, `crc16_table`, `crc32c`, `xxh32_state`, `xxh64_state`.

Dependencies are represented by cross-file type IDs and source locations rather than includes. The chunk references kernel headers such as `include/linux/kfifo.h`, `rhashtable-types.h`, `generic-radix-tree.h`, `string_helpers.h`, `genalloc.h`, `zlib.h`, `lz4.h`, `zstd.h`, and crypto headers. Many referenced `type-id-*` definitions are outside this chunk, so exact primitive aliases and some pointer targets cannot be resolved from the visible data alone.

Integration-wise, each `<function-decl>` binds a source-level declaration to an ELF symbol via `elf-symbol-id`, making this file useful for checking ABI surface changes, not behavior. The `<class-decl>`, `<union-decl>`, `<enum-decl>`, `<typedef-decl>`, array, pointer, and qualified type nodes form the ABI graph that libabigail compares.

Main risks for this fixture are schema and type-graph fragility: changing type IDs, struct member offsets, array lengths, enum values, visibility, or source line metadata can affect expected diffs even when C behavior is unchanged. Flexible or variable-sized constructs are especially sensitive, such as `rs_control.buffers` with an infinite array and `gen_pool_chunk.bits` at the end of the struct. The chunk also begins mid-token and ends inside `ZSTD_CCtx_s`, so analysis is necessarily partial.

Study notes: read this as ABI evidence. Track exported symbol names, parameter/return type IDs, struct sizes, field offsets, enum values, and global variable declarations. Avoid interpreting implementation logic from this XML; it exposes interface shape and binary layout only.
