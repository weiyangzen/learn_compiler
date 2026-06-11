# Research: sources/bpf-next/lib/zlib_deflate/deftree.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_deflate/deftree.c`
- Huffman back-end for deflate: initializes static trees, builds dynamic literal/distance/bit-length trees, chooses stored vs static vs dynamic block encoding, and serializes block payloads.
- Key symbols are `zlib_tr_init()`, `zlib_tr_flush_block()`, `zlib_tr_tally()`, `build_tree()`, `gen_bitlen()`, `send_tree()`, and the static tables like `extra_lbits[]`, `extra_dbits[]`, `bl_order[]`; it relies on `defutil.h` bit I/O and `bitrev32()`.
- Risks/study points: tree overflow repair in `gen_bitlen()` is subtle, `zlib_tr_tally()` drives both statistics and flush heuristics, and `compress_block()` assumes the `pending_buf` / `d_buf` / `l_buf` overlay stays valid.
