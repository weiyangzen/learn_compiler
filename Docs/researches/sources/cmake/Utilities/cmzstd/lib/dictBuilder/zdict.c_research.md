# Research: sources/cmake/Utilities/cmzstd/lib/dictBuilder/zdict.c

## Purpose
`zdict.c` is the central zstd dictionary-construction implementation file in this subset. It provides helper APIs for dictionary inspection, entropy-table generation, final dictionary assembly, the legacy suffix-array-based trainer, and the default high-level training entry point that now delegates to FASTCOVER optimization.

## Important APIs/data structures
- Public helper APIs:
  - `ZDICT_isError()`
  - `ZDICT_getErrorName()`
  - `ZDICT_getDictID()`
  - `ZDICT_getDictHeaderSize()`
  - `ZDICT_finalizeDictionary()`
  - `ZDICT_trainFromBuffer_legacy()`
  - `ZDICT_trainFromBuffer()`
  - `ZDICT_addEntropyTablesFromBuffer()`
- Legacy-training structures:
  - `dictItem`: candidate dictionary segment with position, length, and estimated savings.
  - Internal list-management helpers such as `ZDICT_tryMerge()`, `ZDICT_insertDictItem()`, and `ZDICT_dictSize()`.
- Entropy-analysis structures:
  - `EStats_ress_t`: owns a temporary `ZSTD_CDict`, `ZSTD_CCtx`, and compression workspace for stats collection.
  - `offsetCount_t`: assists ranking common rep offsets.

## Control flow
The file exposes several distinct pipelines.

Dictionary inspection is straightforward: `ZDICT_getDictID()` checks for a valid magic number and reads the stored ID, while `ZDICT_getDictHeaderSize()` allocates temporary entropy-decoding state and calls `ZSTD_loadCEntropy()` to parse the header length.

`ZDICT_finalizeDictionary()` is the main dictionary-assembly path used by both COVER and FASTCOVER. It writes the zstd dictionary magic and a dictionary ID derived from `XXH64()` unless overridden, calls `ZDICT_analyzeEntropy()` to compute HUF/FSE tables from representative samples, shrinks content if the header leaves less room than requested, pads the content if needed to satisfy repcode minimums, then arranges header, optional zero padding, and content into the destination buffer with overlap-safe `memmove()`.

`ZDICT_analyzeEntropy()` compresses each sample block using a raw-content dictionary through deprecated internal compression hooks, extracts literal and sequence statistics from `SeqStore_t`, normalizes them with `FSE_normalizeCount()`, builds a Huffman table with `HUF_buildCTable_wksp()`, and serializes all resulting tables into the dictionary header. It also includes fallback logic (`ZDICT_flatLit()`) for pathological literal distributions that would otherwise be non-encodable.

The legacy training path starts in `ZDICT_trainFromBuffer_legacy()`, which copies samples into a new buffer with a noisy guard band appended, then calls `ZDICT_trainFromBuffer_unsafe_legacy()`. That function initializes a `dictItem` list, computes a minimum repetition threshold from selectivity, and invokes `ZDICT_trainBuffer_legacy()`. `ZDICT_trainBuffer_legacy()` allocates a suffix array plus auxiliary arrays, calls `divsufsort()` on the sample corpus, then scans the corpus position by position. For each uncovered position it calls `ZDICT_analyzePos()` to find repeated substrings with enough savings, merges or inserts those segments into the dictionary candidate list, truncates the chosen segment set to the target size, copies selected content into the tail of the output buffer, and finally adds entropy tables with `ZDICT_addEntropyTablesFromBuffer_advanced()`.

The modern default path is much shorter: `ZDICT_trainFromBuffer()` seeds a `ZDICT_fastCover_params_t` with `d=8`, `steps=4`, and the default compression level, then forwards directly to `ZDICT_optimizeTrainFromBuffer_fastCover()`.

## Dependencies
- Standard C runtime for allocation, I/O diagnostics, memory operations, and timing.
- Zstd internals:
  - `../common/fse.h`, `../common/huf.h`, `../common/bits.h`, `../common/xxhash.h`
  - `../common/zstd_internal.h`
  - `../compress/zstd_compress_internal.h`
- `divsufsort.h` for the legacy suffix-array builder.
- `../zdict.h` for public dictionary-building types and declarations.

## Integration points
- COVER and FASTCOVER both depend on `ZDICT_finalizeDictionary()` to turn raw content into a real zstd dictionary with entropy tables.
- The default `ZDICT_trainFromBuffer()` entry point routes callers toward FASTCOVER optimization, making `fastcover.c` the preferred production trainer while keeping the legacy path available.
- `ZDICT_addEntropyTablesFromBuffer_advanced()` is an internal helper used by the legacy trainer after it has already constructed raw content at the end of the output buffer.
- `ZDICT_getDictHeaderSize()` and `ZDICT_getDictID()` provide lightweight inspection hooks for callers consuming generated dictionaries.

## Risks
- This file mixes modern and deprecated compression internals. The entropy-analysis path uses deprecated APIs and `SeqStore_t` details, so upstream compressor changes can break it even if public zstd APIs remain stable.
- The legacy trainer assumes a noisy guard band after the samples buffer; `ZDICT_trainFromBuffer_legacy()` handles that, but the `_unsafe_legacy` function is easy to misuse internally.
- Statistical header generation can fail on small, uniform, or uncompressible datasets; the code has several explicit failure modes around normalization and Huffman-table writing.
- Dictionary IDs are pseudo-randomized from content hash, which is collision-resistant but not collision-proof across independent dictionaries.
- There is significant temporary allocation pressure: suffix arrays, reverse indexes, mark arrays, compression workspaces, CDicts, CCtxs, and entropy tables are all built transiently.

## Test/build signals
- The file defines and exports both public and static-only experimental zdict APIs, so builds should cover both default public entry points and static-linking-only trainer APIs.
- Many code paths produce zstd-style `size_t` error codes, and negative-path tests should validate those exact conventions with `ZDICT_isError()`.
- Legacy training should be tested separately from default training because it depends on `divsufsort()` and a different set of heuristics and memory assumptions.
- Header-generation correctness can be probed via `ZDICT_getDictID()` and `ZDICT_getDictHeaderSize()` on produced dictionaries, providing a direct integration signal without needing to inspect raw bytes manually.
