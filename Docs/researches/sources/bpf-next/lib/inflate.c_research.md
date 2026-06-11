# Research: sources/bpf-next/lib/inflate.c

Source group: `group-003974-3b4f15e3995f`
Grouped report: `Docs/researches/groups/group-003974-3b4f15e3995f_research.md`

## `sources/bpf-next/lib/inflate.c`
- Purpose: legacy in-kernel gzip/deflate decompressor, including Huffman-table construction, block decoding, gzip header parsing, and CRC/length verification.
- Important symbols: Huffman entry `struct huft`; table builder/free `huft_build()` / `huft_free()`; decode stages `inflate_codes()`, `inflate_stored()`, `inflate_fixed()`, `inflate_dynamic()`, `inflate_block()`, `inflate()`; gzip wrapper `gunzip()`; CRC setup `makecrc()`.
- Dependencies: external decompressor environment from `gzip.h` (`get_byte()`, `flush_window()`, `bytes_out`, `window`, memory pointers, etc.), optional `kmalloc` when `NO_INFLATE_MALLOC`, and architecture watchdog hook `ARCH_HAS_DECOMP_WDOG`.
- Integration role: low-level decompression engine for compressed kernel or init data where zlib proper may be unavailable or too heavy.
- Risks: old hand-rolled code uses extensive globals, gotos, and manual memory management; malformed input maps to small integer error codes; fixed assumptions like 32 KiB sliding window and gzip method 8 are hard-coded.
- Study notes: bitstream decoding is macro-driven through `NEEDBITS` / `DUMPBITS`; dynamic Huffman blocks are built from on-stream code-length trees; `gunzip()` validates gzip flags, skips optional fields, then checks both CRC32 and uncompressed byte count.
