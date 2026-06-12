# Chunk Research: chunk_363dd26f44a0_0004

Source path: `sources/valgrind/coregrind/m_debuginfo/zstddeclib.c`
Line range: 19121-22223

## Scope

This chunk covers the end of dictionary entropy loading, decompression context and stream initialization, streaming decompression dispatch, and the full inlined `decompress/zstd_decompress_block.c` compressed-block decoder. It starts inside the already-open dictionary entropy loader, then defines dictionary insertion and DStream APIs, and ends at the wrapper for deprecated block decompression.

The central responsibilities visible here are:

- Reset and seed `ZSTD_DCtx` decompression state and dictionary references.
- Configure DStream parameters such as max window size, output buffer stability, checksum ignoring, multi-DDict reference mode, Huffman assembly disabling, and max block size.
- Run `ZSTD_decompressStream()` as a staged streaming state machine over frame headers, buffered input, direct decode, and output flushing.
- Decode compressed block headers, literal sections, sequence headers, FSE sequence tables, sequences, and final literals.
- Dispatch between regular, split-literal-buffer, and long-offset/prefetch sequence decoders, with optional BMI2-specialized wrappers.

## APIs And Data Defined

Public or externally visible decompression APIs in this range:

- `ZSTD_decompressBegin()`, `ZSTD_decompressBegin_usingDict()`, and `ZSTD_decompressBegin_usingDDict()` reset a `ZSTD_DCtx` and optionally attach raw dictionaries or prepared `ZSTD_DDict` metadata.
- `ZSTD_getDictID_fromDict()` and `ZSTD_getDictID_fromFrame()` expose dictionary ID discovery from a dictionary blob or frame header.
- `ZSTD_decompress_usingDDict()` calls `ZSTD_decompressMultiFrame()` with an optional prepared dictionary.
- DStream lifecycle helpers: `ZSTD_createDStream()`, `ZSTD_initStaticDStream()`, `ZSTD_createDStream_advanced()`, `ZSTD_freeDStream()`, `ZSTD_DStreamInSize()`, `ZSTD_DStreamOutSize()`, and `ZSTD_sizeof_DStream()`.
- DStream/session setup helpers: `ZSTD_DCtx_loadDictionary_advanced()`, `ZSTD_DCtx_loadDictionary_byReference()`, `ZSTD_DCtx_loadDictionary()`, `ZSTD_DCtx_refPrefix_advanced()`, `ZSTD_DCtx_refPrefix()`, `ZSTD_initDStream_usingDict()`, `ZSTD_initDStream()`, `ZSTD_initDStream_usingDDict()`, `ZSTD_resetDStream()`, and `ZSTD_DCtx_refDDict()`.
- Parameter helpers: `ZSTD_DCtx_setMaxWindowSize()`, `ZSTD_DCtx_setFormat()`, `ZSTD_dParam_getBounds()`, `ZSTD_DCtx_getParameter()`, `ZSTD_DCtx_setParameter()`, and `ZSTD_DCtx_reset()`.
- Sizing helpers: `ZSTD_decodingBufferSize_min()`, `ZSTD_estimateDStreamSize()`, and `ZSTD_estimateDStreamSize_fromFrame()`.
- Streaming entry points: `ZSTD_decompressStream()` and `ZSTD_decompressStream_simpleArgs()`.
- Block decoder entry points: `ZSTD_getcBlockSize()`, `ZSTD_decodeLiteralsBlock_wrapper()`, `ZSTD_buildFSETable()`, `ZSTD_decodeSeqHeaders()`, `ZSTD_decompressBlock_internal()`, `ZSTD_checkContinuity()`, `ZSTD_decompressBlock_deprecated()`, and `ZSTD_decompressBlock()`.

Important internal helpers and data:

- `ZSTD_decompress_insertDictionary()` distinguishes full zstd dictionaries from content-only dictionaries, loads entropy tables, sets `dictID`, and then references remaining dictionary content.
- `ZSTD_decompressContinueStream()` adapts `ZSTD_decompressContinue()` for buffered versus stable-output stream modes.
- `ZSTD_allocateLiteralsBuffer()` chooses literal storage location: after `dst`, in `litExtraBuffer`, or split between the output block and `litExtraBuffer`.
- `ZSTD_decodeLiteralsBlock()` decodes `set_repeat`, `set_compressed`, `set_basic`, and `set_rle` literal encodings, invoking HUF decoders for compressed literals.
- Static default decode tables `LL_defaultDTable`, `OF_defaultDTable`, and `ML_defaultDTable` provide default FSE distributions for literal lengths, offsets, and match lengths.
- `ZSTD_buildSeqTable_rle()`, `ZSTD_buildFSETable_body()`, and `ZSTD_buildSeqTable()` materialize sequence decode tables from RLE, default, repeated, or compressed table encodings.
- Sequence structs `seq_t`, `ZSTD_fseState`, and `seqState_t` hold decoded sequence values, FSE state pointers, the bitstream, and repeat offsets.
- Copy and execution helpers `ZSTD_overlapCopy8()`, `ZSTD_safecopy()`, `ZSTD_safecopyDstBeforeSrc()`, `ZSTD_execSequenceEnd()`, `ZSTD_execSequenceEndSplitLitBuffer()`, `ZSTD_execSequence()`, and `ZSTD_execSequenceSplitLitBuffer()` regenerate output from literals and matches.
- `ZSTD_decodeSequence()` reads one sequence from the bitstream, including repeat-offset rules and 32-bit long-offset handling.
- `ZSTD_decompressSequences_bodySplitLitBuffer()`, `ZSTD_decompressSequences_body()`, and `ZSTD_decompressSequencesLong_body()` implement the main sequence regeneration loops.
- Dispatch wrappers `ZSTD_decompressSequences()`, `ZSTD_decompressSequencesSplitLitBuffer()`, and `ZSTD_decompressSequencesLong()` select BMI2 variants when enabled.
- `ZSTD_getOffsetInfo()` and `ZSTD_maxShortOffset()` support long-offset and prefetch decoder selection.

## Control Flow

Dictionary and context setup begins by completing entropy-table loading from a full dictionary: the visible tail validates three repeat offsets against dictionary content size and stores them in `entropy->rep`. `ZSTD_decompress_insertDictionary()` then chooses between content-only mode and full dictionary mode by checking `ZSTD_MAGIC_DICTIONARY`, reads `dictID`, calls `ZSTD_loadDEntropy()`, marks literal and FSE entropy as present, and references the remaining dictionary content.

`ZSTD_decompressBegin()` is a broad DCtx reset: it initializes expected input size, frame stage, byte counters, prefix/dictionary pointers, HUF/FSE entropy flags, dictionary ID, block type, repcodes, table pointers, and frame-decompression mode. The `usingDict` and `usingDDict` variants call this reset and then insert or copy dictionary parameters. `ZSTD_decompressBegin_usingDDict()` also records whether a DDict is cold by comparing its end pointer with the current `dictEnd`, which later influences prefetch behavior.

The stream setup APIs require `streamStage == zdss_init` before mutating dictionaries or parameters. Loading a raw dictionary builds a local DDict and makes `dctx->ddict` point at it; referencing a DDict can optionally add it to `ddictSet` when multiple-Ddict mode is enabled. Reset can reset only session state, only parameters, or both, with parameter reset clearing dictionaries.

`ZSTD_decompressStream()` is the main streaming state machine:

1. Validate `input->pos <= input->size`, `output->pos <= output->size`, and stable-output-buffer requirements.
2. In `zdss_init`, initialize header/input/output positions, legacy version state, hostage byte state, and expected output buffer, then fall through.
3. In `zdss_loadHeader`, parse enough header bytes with `ZSTD_getFrameHeader_advanced()`, optionally select a DDict from a set, detect legacy frames if enabled, return a size hint when more header input is needed, and take a single-pass shortcut when the full frame and sufficient output space are already available.
4. After a complete header, call `ZSTD_decompressBegin_usingDDict()`, classify skippable versus normal frames, decode frame header fields, enforce `maxWindowSize`, apply `maxBlockSizeParam`, and resize input/output buffers as needed.
5. In `zdss_read`, ask `ZSTD_nextSrcSizeToDecompressWithInputSize()` for the next required chunk. If enough source is available, decode directly from caller input; otherwise transition to buffered load.
6. In `zdss_load`, accumulate bytes into `zds->inBuff` unless the frame is skippable, then decode the buffered chunk.
7. In `zdss_flush`, copy buffered decompressed output to the caller buffer and either resume reading or return a hint when output remains.
8. After the loop, update input/output positions, update expected stable buffer state, enforce forward-progress limits, handle frame completion and hostage-byte release, and return the next source-size hint.

Compressed-block control starts in `ZSTD_decompressBlock_internal()`. It rejects compressed blocks larger than `ZSTD_blockSizeMax(dctx)`, decodes literals, builds sequence tables from the remaining source, validates destination availability for nonzero sequence counts, chooses long-offset and prefetch modes, clears `ddictIsCold`, and dispatches to the appropriate sequence decoder.

Literal decoding first derives the literal encoding type from `istart[0] & 3`. Compressed or repeated literals parse variable-size literal headers, allocate a literal buffer, optionally prefetch a cold Huffman table, and invoke single-stream or four-stream HUF decompression. Basic literals may either be copied into an internal/split buffer or directly referenced from the compressed stream when wildcopy overread is safe. RLE literals fill the chosen literal buffer with one byte.

Sequence header decoding parses `nbSeq`, validates the FSE descriptor byte, builds LL, OF, and ML tables, and returns the header size consumed. FSE table construction uses RLE/default/repeat/compressed paths; compressed tables call `FSE_readNCount()` and then `ZSTD_buildFSETable()`.

Sequence execution decodes one `seq_t` at a time with `ZSTD_decodeSequence()`, then regenerates output by copying literals followed by a match. Fast paths use `ZSTD_copy16()` and `ZSTD_wildcopy()` when bounds allow. Slow paths handle literal-buffer exhaustion, near-end output copies, 32-bit pointer-overflow risk, ext-dict matches, and split literal buffers.

## State And Data Effects

This chunk mutates substantial `ZSTD_DCtx` and `ZSTD_DStream` state:

- Frame/session fields: `expected`, `stage`, `streamStage`, `processedCSize`, `decodedSize`, `isFrameDecompression`, `bType`, `fParams`, `hostageByte`, `noForwardProgress`, `legacyVersion`, and `previousLegacyVersion`.
- History and dictionary fields: `previousDstEnd`, `prefixStart`, `virtualStart`, `dictEnd`, `dictID`, `ddict`, `ddictLocal`, `dictUses`, `ddictSet`, and `ddictIsCold`.
- Entropy fields: `entropy.hufTable`, `entropy.LLTable`, `entropy.MLTable`, `entropy.OFTable`, `entropy.rep`, `litEntropy`, `fseEntropy`, `LLTptr`, `MLTptr`, `OFTptr`, and `HUFptr`.
- Stream buffers: `headerBuffer`, `lhSize`, `inBuff`, `inBuffSize`, `inPos`, `outBuff`, `outBuffSize`, `outStart`, `outEnd`, and `oversizedDuration`.
- Literal decoding fields: `litBuffer`, `litBufferEnd`, `litBufferLocation`, `litExtraBuffer`, `litPtr`, and `litSize`.
- Parameter fields: `maxWindowSize`, `format`, `outBufferMode`, `forceIgnoreChecksum`, `refMultipleDDicts`, `disableHufAsm`, and `maxBlockSizeParam`.

Memory effects include allocation and freeing of stream buffers via Valgrind wrappers `VG_(malloc)` and `VG_(free)` in `ZSTD_decompressStream()`, allocation of local DDicts in dictionary loading, and writes to caller-provided output buffers during block and stream decompression.

The sequence decoders update repeat offsets after a block by copying `seqState.prevOffset` back to `dctx->entropy.rep`. That state carries across blocks and is also populated from dictionaries, so corruption or missed updates affect later sequence interpretation.

## Dependencies

Visible and inferred dependencies include:

- Earlier definitions in this file for `ZSTD_DCtx`, `ZSTD_DStream`, `ZSTD_DDict`, frame headers, stream stages, dictionary helpers, reset parameter defaults, error macros, and block/frame decode primitives.
- `ZSTD_refDictContent()`, `ZSTD_loadDEntropy()`, `ZSTD_copyDDictParameters()`, `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, `ZSTD_getDDict()`, `ZSTD_createDDict_advanced()`, `ZSTD_clearDict()`, `ZSTD_DCtx_resetParameters()`, `ZSTD_createDDictHashSet()`, `ZSTD_DDictHashSet_addDDict()`, and `ZSTD_DCtx_selectFrameDDict()` from surrounding dictionary/DDict code.
- Frame parsing and block progression helpers: `ZSTD_startingInputLength()`, `ZSTD_getFrameHeader()`, `ZSTD_getFrameHeader_advanced()`, `ZSTD_decodeFrameHeader()`, `ZSTD_findFrameCompressedSize_advanced()`, `ZSTD_nextSrcSizeToDecompress()`, `ZSTD_nextSrcSizeToDecompressWithInputSize()`, `ZSTD_nextInputType()`, `ZSTD_decompressContinue()`, `ZSTD_decompressMultiFrame()`, `ZSTD_isSkipFrame()`, and skippable-frame constants.
- Optional legacy support guarded by `ZSTD_LEGACY_SUPPORT`, including `ZSTD_isLegacy()`, `ZSTD_initLegacyStream()`, and `ZSTD_decompressLegacyStream()`.
- Common memory, bit, entropy, and CPU helpers: `MEM_readLE16/24/32`, `MEM_write64`, `MEM_32bits()`, `MEM_64bits()`, `BIT_*`, `FSE_readNCount()`, `HUF_*`, `ZSTD_memcpy()`, `ZSTD_memmove()`, `ZSTD_memset()`, `ZSTD_wildcopy()`, `ZSTD_copy8()`, `ZSTD_copy16()`, `PREFETCH_AREA()`, `PREFETCH_L1()`, and BMI2 dispatch macros.
- Zstd format constants such as `ZSTD_BLOCKSIZE_MAX`, `ZSTD_blockHeaderSize`, `ZSTD_WINDOWLOG_MAX`, `ZSTD_WINDOWLOG_ABSOLUTEMIN`, `WILDCOPY_OVERLENGTH`, `ZSTD_LITBUFFEREXTRASIZE`, `MaxLL`, `MaxML`, `MaxOff`, `LL_base`, `ML_base`, `OF_base`, and their bit-count tables.
- Valgrind-local allocation wrappers and naming conventions are used instead of standard `malloc/free` in the streaming buffer resize path.

## Risks And Invariants

- Boundary risk: lines 19121-19137 are the tail of `ZSTD_loadDEntropy()`. The HUF/FSE dictionary entropy parsing setup and earlier validation are before this chunk, so the visible repeat-offset validation is not self-contained.
- Most public configuration functions require `streamStage == zdss_init`. Calling them mid-stream returns `stage_wrong`; this invariant protects dictionary, parameter, and buffer state from changing during active decompression.
- Stable output mode is strict: after the initial call, `ZSTD_checkOutBuffer()` requires `dst`, `pos`, and `size` to exactly match the previously expected output buffer. Violations return `dstBuffer_wrong`.
- Stream buffer resizing must preserve static-context constraints. Dynamic contexts free and reallocate `inBuff`; static contexts must fit `neededInBuffSize + neededOutBuffSize` inside `staticSize - sizeof(ZSTD_DCtx)`.
- The hostage-byte logic deliberately decrements `input->pos` when output is not fully flushed at frame end. This is subtle but necessary to avoid reporting frame completion before the last output bytes are released.
- Literal storage selection is safety-critical. `ZSTD_allocateLiteralsBuffer()` and split-buffer transitions prevent later output writes from overwriting literals that have not yet been consumed.
- Fast sequence execution intentionally permits wildcopy overreads/overwrites within bounded slack. The slow paths must catch near-end cases, literal exhaustion, and 32-bit pointer overflow risks before fast wildcopies execute.
- Repeat-offset logic in `ZSTD_decodeSequence()` maps zero or invalid offsets into values that will be rejected later. A malformed stream may be detected at sequence execution rather than decode time.
- Ext-dict match handling depends on coherent `prefixStart`, `virtualStart`, and `dictEnd`. `ZSTD_checkContinuity()` updates these for non-contiguous deprecated block decompression, while frame decompression depends on surrounding context setup.
- `ZSTD_getOffsetInfo()` inspects the offset FSE table only after sequence headers have built it. Calling it with no sequences is guarded by `nbSeq != 0`; otherwise the offset table may be uninitialized.
- Conditional compilation can remove either short or long sequence decoder families. Dispatch code is wrapped carefully, but build-time combinations affect which paths are present and tested.
- The chunk has performance-sensitive inline assembly alignment for GCC/x86_64. These blocks are not semantic logic, but compiler/version changes can affect decompression performance and are intentionally specific.
- `ZSTD_decompressBlock_internal()` returns from inside conditional decoder dispatch blocks. If build flags force incompatible decoder availability, correctness depends on the preprocessor guards above matching the compile-time configuration.

## Unresolved Cross-Chunk References

- The start of `ZSTD_loadDEntropy()` and earlier dictionary entropy parsing are before line 19121.
- Definitions of `ZSTD_DCtx`, `ZSTD_DStream`, `ZSTD_DDict`, stream stage enums, block type enums, reset directives, dictionary use modes, and decompression parameters are outside this chunk.
- Raw block types other than compressed blocks, frame checksum handling, frame header parsing, and `ZSTD_decompressContinue()` are implemented earlier in the same oversized source.
- DDict construction, DDict hash-set lookup/selection, local dictionary cleanup, and fuzzing-only dictionary content fields are defined outside this range.
- The exact definitions of HUF, FSE, BIT, MEM, wildcopy, prefetch, BMI2, error, and Valgrind allocation macros are provided by earlier inlined headers or earlier chunks.
- `ZSTD_decompressBlock_internal()` is the compressed-block path only; callers that select raw, RLE, skippable, or frame-level behavior live outside this chunk.
- The next chunk after line 22223 is outside the inlined block decoder; any later aliases, exports, or file-level closing declarations are not visible here.
