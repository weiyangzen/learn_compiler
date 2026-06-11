# Research: sources/bpf-next/lib/zstd/decompress/huf_decompress.c

Source group: `group-003993-91f0067642fd`
Grouped report: `Docs/researches/groups/group-003993-91f0067642fd_research.md`

## `sources/bpf-next/lib/zstd/decompress/huf_decompress.c`
Purpose: core Huffman decode backend used by Zstd decompression. It builds decode tables from compressed Huffman stats, then decodes either 1 stream or 4 interleaved streams, with two table formats: `X1` (single-symbol entries) and `X2` (double-symbol entries).

Important symbols/configuration:
- `HUF_DECODER_FAST_TABLELOG 11`: fast-path requires this table log.
- Feature switches: `HUF_ENABLE_FAST_DECODE`, `HUF_FORCE_DECOMPRESS_X1`, `HUF_FORCE_DECOMPRESS_X2`, `DYNAMIC_BMI2`, `ZSTD_ENABLE_ASM_X86_64_BMI2`.
- `DTableDesc`: packed header read from `HUF_DTable`; controls `maxTableLog`, `tableType`, `tableLog`.
- Fast-path plumbing: `HUF_DecompressFastArgs`, `HUF_DecompressFastArgs_init()`, `HUF_initRemainingDStream()`, `HUF_DGEN()` BMI2 wrapper generator.
- X1 table/data path: `HUF_DEltX1`, `HUF_readDTableX1_wksp()`, `HUF_decodeStreamX1()`, `HUF_decompress{1,4}X1_*`.
- X2 table/data path: `HUF_DEltX2`, `HUF_readDTableX2_wksp()`, `HUF_fillDTableX2*()`, `HUF_decodeStreamX2()`, `HUF_decompress{1,4}X2_*`.
- Algorithm selector: `HUF_selectDecoder()` estimates X1 vs X2 from `(dstSize, cSrcSize)`.

Dependencies:
- Bitstream/FSE/HUF/Zstd internals from `../common/*`.
- Low-level endianness and word-size assumptions via `mem.h`, `bits.h`.
- Optional BMI2/ASM entry points for x86-64 fast loops.

Integration role:
- Supplies the Huffman stage used by literal decoding and dictionary entropy loading.
- Exposes workspace-based entry points (`*_wksp`) that higher-level decompression code can call without heap allocation.
- Supports both “read table from compressed source” and “use prebuilt `HUF_DTable`” flows.

Risks:
- Fast loops assume 64-bit little-endian and exact table log; otherwise they silently fall back. Portability mistakes here would be subtle.
- Many corruption checks depend on pointer/order invariants across 4 streams; off-by-one issues would become memory-safety bugs.
- `X2` path is materially more complex than `X1`, especially second-level table filling and partial-last-symbol handling.
- Performance-sensitive manual unrolling and target-attribute dispatch complicate debugging and ABI/compiler behavior.

Study notes:
- Read in this order: `HUF_selectDecoder()` -> `HUF_decompress4X_usingDTable()` -> chosen `*_internal()` -> fallback body vs fast loop.
- For table construction, compare `HUF_readDTableX1_wksp()` and `HUF_readDTableX2_wksp()`; both start from `HUF_readStats_wksp()`, then diverge in table layout.
- The fast path is a bounded bulk decoder, then finishes each stream with the generic `BIT_DStream_t` decoder.
