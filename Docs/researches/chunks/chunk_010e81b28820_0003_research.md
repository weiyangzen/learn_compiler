# Chunk Research: chunk_010e81b28820_0003

Source: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 12500-19120

## Scope Overview

This chunk spans four major regions of the amalgamated zstd decoder source:

- The tail and shared body of inlined `xxhash.h`, especially XXH3/XXH128 vector, scalar, one-shot, streaming, canonical, and secret-generation paths.
- Inlined `zstd_trace.h` and common zstd constants/helpers from `zstd_internal.h` and `zstd_common.c`.
- Inlined `decompress/huf_decompress.c`, including Huffman DTable construction, X1/X2 decoders, fast BMI2/ASM-capable 4-stream loops, and public decompression selectors.
- The start of decompression dictionary and frame decompression code, through the beginning of `ZSTD_loadDEntropy()`, which is cut off at the chunk end.

The chunk begins mid-function in an AVX2 XXH3 secret initialization area and ends mid-call inside `ZSTD_loadDEntropy()` while building the literal-length FSE table.

## APIs And Entry Points

XXH3 and XXH128 APIs visible in this chunk:

- `XXH3_64bits()`, `XXH3_64bits_withSecret()`, `XXH3_64bits_withSeed()`, `XXH3_64bits_withSecretandSeed()`.
- Streaming state APIs under `!XXH_NO_STREAM`: `XXH3_createState()`, `XXH3_freeState()`, `XXH3_copyState()`, `XXH3_64bits_reset*()`, `XXH3_64bits_update()`, `XXH3_64bits_digest()`.
- 128-bit APIs: `XXH3_128bits()`, `XXH3_128bits_withSecret()`, `XXH3_128bits_withSeed()`, `XXH3_128bits_withSecretandSeed()`, `XXH128()`.
- 128-bit streaming wrappers reuse the 64-bit reset/update path and provide `XXH3_128bits_digest()`.
- Utility APIs: `XXH128_isEqual()`, `XXH128_cmp()`, `XXH128_canonicalFromHash()`, `XXH128_hashFromCanonical()`, `XXH3_generateSecret()`, `XXH3_generateSecret_fromSeed()`.

Zstd public/common APIs visible:

- Version/error functions: `ZSTD_versionNumber()`, `ZSTD_versionString()`, `ZSTD_isError()`, `ZSTD_getErrorName()`, `ZSTD_getErrorCode()`, `ZSTD_getErrorString()`.
- Huffman APIs: `HUF_readDTableX1_wksp()`, `HUF_readDTableX2_wksp()`, `HUF_decompress1X_DCtx_wksp()`, `HUF_decompress1X_usingDTable()`, `HUF_decompress1X1_DCtx_wksp()`, `HUF_decompress1X2_DCtx_wksp()`, `HUF_decompress4X_usingDTable()`, `HUF_decompress4X_hufOnly_wksp()`, plus internal X1/X2 using-DTable helpers.
- DDict APIs: `ZSTD_createDDict_advanced()`, `ZSTD_createDDict()`, `ZSTD_createDDict_byReference()`, `ZSTD_initStaticDDict()`, `ZSTD_freeDDict()`, `ZSTD_estimateDDictSize()`, `ZSTD_sizeof_DDict()`, `ZSTD_getDictID_fromDDict()`, `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, `ZSTD_copyDDictParameters()`.
- DCtx and frame APIs: `ZSTD_initStaticDCtx()`, `ZSTD_createDCtx_advanced()`, `ZSTD_createDCtx()`, `ZSTD_freeDCtx()`, `ZSTD_copyDCtx()`, `ZSTD_isFrame()`, `ZSTD_isSkippableFrame()`, `ZSTD_frameHeaderSize()`, `ZSTD_getFrameHeader_advanced()`, `ZSTD_getFrameHeader()`, `ZSTD_getFrameContentSize()`, `ZSTD_readSkippableFrame()`, `ZSTD_findDecompressedSize()`, `ZSTD_getDecompressedSize()`, `ZSTD_findFrameCompressedSize()`, `ZSTD_decompressBound()`, `ZSTD_decompressionMargin()`, `ZSTD_insertBlock()`, `ZSTD_decompress_usingDict()`, `ZSTD_decompressDCtx()`, `ZSTD_decompress()`, `ZSTD_nextSrcSizeToDecompress()`, `ZSTD_nextInputType()`, `ZSTD_decompressContinue()`.
- Internal prototypes in this chunk but implemented elsewhere or later include `ZSTD_getcBlockSize()`, `ZSTD_decodeSeqHeaders()`, `ZSTD_decompressBlock_internal()`, `ZSTD_buildFSETable()`, `ZSTD_decompressBlock_deprecated()`, and `ZSTD_checkContinuity()`.

## XXH3 / XXH128 Control Flow And State

The XXH3 section selects an accumulator backend through `XXH_VECTOR` macros. It defines or maps `XXH3_accumulate_512`, `XXH3_accumulate`, `XXH3_scrambleAcc`, and `XXH3_initCustomSecret` to AVX512, AVX2, SSE2, NEON, VSX, SVE, or scalar implementations. `XXH_SIZE_OPT >= 1` forces scalar secret initialization even if vector hashing is enabled.

The visible vector backends implement the same core algorithm:

- Accumulate 64-byte stripes into eight 64-bit lanes.
- Mix input lanes with secret lanes using XOR, 32x32-to-64 multiplication, and adjacent-lane swaps.
- Scramble accumulators after each secret-sized block using a right shift by 47, secret XOR, and multiplication by `XXH_PRIME32_1`.
- Initialize seeded custom secrets by adding/subtracting the seed against the default secret.

The scalar fallback consists of `XXH3_scalarRound()`, `XXH3_accumulate_512_scalar()`, `XXH3_scalarScrambleRound()`, `XXH3_scrambleAcc_scalar()`, and `XXH3_initCustomSecret_scalar()`. NEON and SVE mix scalar helper usage with vector code for architecture-specific performance and lane-count reasons.

Long XXH3 hashing uses `XXH3_hashLong_internal_loop()`: it calculates stripes per block from the secret size, accumulates full blocks, scrambles after each block, processes a partial block, then always processes a final stripe from the end of the input with a shifted secret offset. `XXH3_hashLong_64b_internal()` initializes the accumulator with `XXH3_INIT_ACC`, runs the long loop, and merges lanes using `XXH3_mergeAccs()`. The 128-bit long path does the same but merges the accumulator twice with different secret offsets and length-derived starts.

Short and midsize XXH3 paths route by length:

- 64-bit: `XXH3_64bits_internal()` dispatches to `XXH3_len_0to16_64b()`, `XXH3_len_17to128_64b()`, `XXH3_len_129to240_64b()`, or a long-hash function pointer.
- 128-bit: `XXH3_128bits_internal()` dispatches similarly to 128-bit short/midsize routines or a long 128-bit function pointer.

Streaming XXH3 state is maintained in `XXH3_state_t` fields such as `acc`, `buffer`, `bufferedSize`, `totalLen`, `nbStripesSoFar`, `nbStripesPerBlock`, `secretLimit`, `seed`, `useSeed`, `extSecret`, and `customSecret`. `XXH3_update()` buffers small inputs, completes the internal buffer when needed, consumes stripes with `XXH3_consumeStripes()`, and saves the last stripe for digest catch-up. `XXH3_digest_long()` copies the accumulator before finalizing, so digesting does not mutate streaming state.

## Zstd Common, Trace, And Shared Helpers

The chunk defines optional weak-symbol tracing structures and declarations when `ZSTD_TRACE` is enabled. `ZSTD_DCtx_trace_end()` later emits decompression trace records using `ZSTD_trace_decompress_end()` when tracing is active.

Common zstd constants define block/frame sizes, symbol limits, FSE table logs, default normalized distributions, and base/bit tables used for literal length, match length, and offset decoding. Shared copy helpers include `ZSTD_copy8()`, `ZSTD_copy16()`, `ZSTD_wildcopy()`, and `ZSTD_limitCopy()`. The wildcopy helper deliberately may over-read/write within `WILDCOPY_OVERLENGTH` and has separate behavior for non-overlap versus source-before-destination overlap.

Valgrind-local allocation wrappers appear through `VG_(malloc)`, `VG_(calloc)`, `VG_(free)`, and `VG_(memset)`, replacing ordinary allocation in several places.

## Huffman Decoder Control Flow And State

The Huffman section supports two decoding table formats:

- X1: one symbol per table lookup using `HUF_DEltX1`.
- X2: up to two symbols per table lookup using `HUF_DEltX2`.

`HUF_readDTableX1_wksp()` reads Huffman weights with `HUF_readStats_wksp()`, optionally rescales weights to target the fast table log, sorts symbols by weight, and fills repeated DTable ranges according to weight-derived run length. `HUF_decodeStreamX1()` decodes a bitstream with unrolled decode/reload steps, and the 1-stream and 4-stream X1 decompression bodies validate bitstream end state and output segment boundaries.

`HUF_readDTableX2_wksp()` builds a larger two-symbol table. It reads weights, computes rank starts and rank values, sorts symbols, and calls `HUF_fillDTableX2()` / `HUF_fillDTableX2Level2()` / `HUF_fillDTableX2ForWeight()` to populate first-level and second-level table entries. `HUF_decodeStreamX2()` handles normal and last-symbol decode cases, with special logic to avoid over-consuming when the last lookup represents two symbols but only one output byte remains.

Fast 4-stream decode uses `HUF_DecompressFastArgs` to store four input pointers, output pointers, bit containers, DTable pointer, input lower bound, output end, and stream ends. `HUF_DecompressFastArgs_init()` rejects unsupported conditions such as non-little-endian, 32-bit targets, tiny outputs, short stream lengths, or table logs not equal to `HUF_DECODER_FAST_TABLELOG`. Fast C loops for X1 and X2 copy state into locals, decode in manually unrolled batches, reload by counting trailing zeros, and write final state back to `args`. Optional ASM loop declarations are selected on x86-64 BMI2 when enabled and not disabled by flags.

Decoder selection happens in `HUF_selectDecoder()`, using a static timing table to choose X1 versus X2 based on compressed-to-decompressed size ratio and output size. `HUF_decompress1X_DCtx_wksp()` handles raw-copy and RLE shortcuts before selecting the algorithm. `HUF_decompress4X_hufOnly_wksp()` validates input and dispatches to X1 or X2 4-way table read/decode paths.

## DDict, DCtx, And Frame Decompression Control Flow

`ZSTD_entropyDTables_t` groups FSE decoding tables, a Huffman DTable, repeat offsets, and workspace. `ZSTD_DCtx_s` is defined in full, including entropy pointers, entropy tables, workspace, frame parameters, checksum state, dictionary references, streaming buffers, literal buffers, tracing context, BMI2 flag, and multi-DDict hash set state.

`ZSTD_DDict_s` owns or references dictionary content, stores parsed entropy tables, dictionary ID, and allocator metadata. `ZSTD_initDDict_internal()` either references or copies dictionary bytes, initializes the Huffman table header, then calls `ZSTD_loadEntropy_intoDDict()` to parse entropy when the dictionary is a full zstd dictionary. `ZSTD_copyDDictParameters()` transfers dictionary history and entropy pointers into a `ZSTD_DCtx`.

Multiple DDict support uses open addressing in `ZSTD_DDictHashSet`. `ZSTD_DDictHashSet_getIndex()` hashes dict IDs with `XXH64`; insertion replaces existing entries with the same dict ID or probes forward; expansion doubles table size and rehashes entries. `ZSTD_DCtx_selectFrameDDict()` selects a matching DDict after frame header decode when multiple dictionary references are enabled.

DCtx initialization resets default parameters, clears dictionary/streaming state, optionally records BMI2 support, and sets frame decompression defaults. Heap DCtx allocation uses `VG_(malloc)`; static DCtx requires 8-byte alignment and enough workspace. `ZSTD_freeDCtx()` rejects static contexts, frees local dictionaries, input buffer, legacy context when compiled, hash set, and the context itself.

Frame parsing starts with magic/skippable checks and header-size calculation. `ZSTD_getFrameHeader_advanced()` supports normal and magicless zstd formats, skippable frames, dictionary IDs, checksum flags, single-segment frames, window descriptors, and content-size fields. `ZSTD_decodeFrameHeader()` stores decoded frame parameters into `dctx`, selects a frame-specific DDict if configured, checks dictionary ID unless fuzzing mode disables it, and initializes checksum state when needed.

Frame-size helpers iterate over blocks with `ZSTD_getcBlockSize()` to compute compressed size, decompressed bound, decompression margin, or total decompressed size across concatenated frames and skippable frames.

`ZSTD_decompressFrame()` decodes one frame: parse frame header, optionally shrink max block size, loop through blocks, dispatch compressed blocks to `ZSTD_decompressBlock_internal()`, raw blocks to `ZSTD_copyRawBlock()`, and RLE blocks to `ZSTD_setRleBlock()`, update checksum, enforce declared frame content size, verify checksum, emit trace end, and advance caller source pointers. `ZSTD_decompressMultiFrame()` handles legacy frames when compiled, skips skippable frames, initializes dictionary or DDict state per frame, checks continuity, and repeatedly calls `ZSTD_decompressFrame()`.

The advanced synchronous streaming API uses `dctx->stage`, `dctx->expected`, `dctx->bType`, `dctx->rleSize`, `processedCSize`, and `decodedSize`. `ZSTD_decompressContinue()` is a state machine over frame header size, frame header decode, block header decode, block body decode, checksum check, skippable header, and skip-frame stages. It allows partial raw-block input via `ZSTD_nextSrcSizeToDecompressWithInputSize()` but compressed and RLE blocks are not streamable within the block.

## Dependencies

Visible dependencies within or referenced by this chunk include:

- XXH helpers and constants from earlier in `xxhash.h`: `XXH3_kSecret`, `XXH_readLE*`, `XXH_writeLE64`, `XXH3_mul128_fold64`, `XXH_mult64to128`, `XXH3_avalanche`, `XXH64_avalanche`, `XXH_xorshift64`, prime constants, alignment macros, vector typedefs, and target-attribute macros.
- SIMD/platform intrinsics for AVX2, SSE2, NEON/WASM SIMD128, VSX, SVE, AArch64 inline assembly, and optional x86 BMI2/ASM fast Huffman loops.
- Bitstream and memory helpers: `BIT_DStream_t`, `BIT_initDStream()`, `BIT_reloadDStream()`, `BIT_reloadDStreamFast()`, `BIT_lookBitsFast()`, `BIT_skipBits()`, `BIT_endOfDStream()`, `MEM_read*`, `MEM_write*`, `MEM_isLittleEndian()`, `MEM_32bits()`, `ZSTD_countTrailingZeros64()`.
- Entropy parsing/building: `HUF_readStats_wksp()`, `FSE_readNCount()`, `ZSTD_buildFSETable()`.
- Zstd frame/block functions: `ZSTD_getcBlockSize()`, `ZSTD_decompressBlock_internal()`, `ZSTD_decompressBegin_usingDict()`, `ZSTD_decompressBegin_usingDDict()`, `ZSTD_checkContinuity()`.
- Error/reporting macros: `ERROR()`, `RETURN_ERROR()`, `RETURN_ERROR_IF()`, `FORWARD_IF_ERROR()`, `CHECK_F()`, `ERR_isError()`, `ERR_getErrorName()`, `ERR_getErrorCode()`, `ERR_getErrorString()`.
- Valgrind allocation/memory wrappers: `VG_(malloc)`, `VG_(calloc)`, `VG_(free)`, `VG_(memset)`.

## Risks And Edge Cases

- Many XXH and HUF paths depend on strict alignment contracts enforced mostly by assertions. Production builds without assertions rely on callers and static allocation layout to satisfy these constraints.
- `XXH3_64bits_withSecretandSeed()` and `XXH3_128bits_withSecretandSeed()` ignore the custom secret for inputs up to `XXH3_MIDSIZE_MAX`, using the default secret plus seed instead. This is intentional upstream behavior but is easy to misunderstand.
- `XXH3_64bits_reset_withSecret()` calls `XXH3_reset_internal()` before checking `secret == NULL` and `secretSize < XXH3_SECRET_SIZE_MIN`; however `XXH3_reset_internal()` only stores the pointer and derives size fields, with the size condition asserted. In release builds, invalid inputs are reported after state mutation.
- `XXH_alignedMalloc()` stores a one-byte offset before the returned pointer and must be paired only with `XXH_alignedFree()`.
- Huffman fast decode is deliberately narrow: little-endian, 64-bit, table log 11, enough input per stream, enough output, and no disabled-fast flag. It falls back when unsuitable, but corruption detection depends on careful pointer ordering and final stream validation.
- The HUF fast loops use manual unrolling, trailing-zero-based bit consumption, and raw table casts; small changes could break bounds assumptions or endian/layout assumptions.
- `ZSTD_DDictHashSet_emplaceDDict()` wraps the index by applying the range mask before incrementing. Because the table size is a power of two and load is bounded, this probes through the ring, but the order is unusual and should be reviewed carefully if changed.
- Several public size-discovery APIs convert internal errors into sentinel values such as `ZSTD_CONTENTSIZE_ERROR` or `0`, so callers must distinguish "unknown", "empty", and "error" according to the specific API contract.
- In-place frame decompression clamps `oBlockEnd` when input lies inside the output window to avoid overwriting unread compressed data and to constrain literal placement. This coupling depends on later `ZSTD_decompressBlock_internal()` respecting the destination capacity.
- Streaming decompression permits partial raw block consumption but sets `expected = 0` for compressed and RLE block bodies, so callers must obey `ZSTD_nextSrcSizeToDecompress*()` exactly.
- The chunk ends inside `ZSTD_loadDEntropy()`, so the final literal-length FSE table build and repeat-code parsing/validation are unresolved here.

## Unresolved Cross-Chunk References

- The first lines belong to the tail of an AVX2 XXH3 routine that starts before line 12500.
- Earlier XXH3 short 64-bit routines (`XXH3_len_0to16_64b()`, `XXH3_len_17to128_64b()`, `XXH3_len_129to240_64b()`), default secret definition, vector macro definitions, and primitive read/write/hash helpers are defined before this chunk.
- `XXH3_accumulate_512_avx512`, `XXH3_accumulate_avx512`, `XXH3_scrambleAcc_avx512`, `XXH3_initCustomSecret_avx512`, and parts of AVX2 setup are referenced through macro selection but are outside the visible start of this chunk.
- `HUF_readStats_wksp()`, bitstream primitives, FSE parsing, and many memory helper definitions are included earlier or in skipped inlined headers.
- `ZSTD_decompressBegin_usingDict()`, `ZSTD_decompressBegin_usingDDict()`, `ZSTD_decompressBlock_internal()`, `ZSTD_buildFSETable()`, `ZSTD_checkContinuity()`, and `ZSTD_getcBlockSize()` are used or prototyped here but implemented later or elsewhere.
- Legacy support hooks are conditional and unresolved in this amalgamation, including `ZSTD_isLegacy()`, `ZSTD_findFrameCompressedSizeLegacy()`, `ZSTD_decompressLegacy()`, and `ZSTD_freeLegacyStreamContext()`.
- `ZSTD_loadDEntropy()` continues past line 19120; visible code has parsed Huffman, offset-code, and match-length entropy, and has started literal-length entropy table construction but not completed it.
