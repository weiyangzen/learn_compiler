# Research: sources/binutils-gdb/zlib/trees.c

Source group: `group-000673-7331ecb4d131`
Grouped report: `Docs/researches/groups/group-000673-7331ecb4d131_research.md`

## `sources/binutils-gdb/zlib/trees.c`
- Purpose: core deflate-side Huffman-tree builder and block emitter for stored, static-Huffman, and dynamic-Huffman blocks.
- Important symbols/configuration: tables `extra_lbits`, `extra_dbits`, `extra_blbits`, `bl_order`; static-tree descriptors; bit I/O helpers `send_bits`, `bi_flush`, `bi_windup`; tree builders `gen_codes`, `gen_bitlen`, `build_tree`, `build_bl_tree`; public internal entry points `_tr_init`, `_tr_stored_block`, `_tr_flush_bits`, `_tr_align`, `_tr_flush_block`, `_tr_tally`.
- Dependencies/integration: includes `deflate.h`; depends on `ct_data`, `deflate_state`, block-type constants, and generated/static lookup tables from `trees.h` unless building with `GEN_TREES_H`; drives how `deflate.c` serializes token buffers into DEFLATE bitstreams.
- Risks/study notes: this file is central to format correctness and compression ratio; logic around overflow repair in `gen_bitlen()` and encoding choice in `_tr_flush_block()` is high-value study material; many behaviors are compile-time configurable (`ZLIB_DEBUG`, `FORCE_STATIC`, `FORCE_STORED`, `NO_INIT_GLOBAL_POINTERS`, `GEN_TREES_H`).
