# Research: sources/cmake/Utilities/cmzstd/lib/common/huf.h

## Purpose
`huf.h` defines the public and advanced API for the Huffman codec used by `cmzstd`. It covers both compression and decompression, plus table serialization, table reuse, workspace sizing, and decoder selection heuristics.

## Important APIs/data structures
- Basic utilities: `HUF_compressBound()`, `HUF_isError()`, and `HUF_getErrorName()`.
- Core constants: `HUF_BLOCKSIZE_MAX`, `HUF_TABLELOG_MAX`, `HUF_TABLELOG_DEFAULT`, and `HUF_SYMBOLVALUE_MAX`.
- Static allocation macros for compression and decompression tables: `HUF_CREATE_STATIC_CTABLE()`, `HUF_CREATE_STATIC_DTABLEX1()`, and `HUF_CREATE_STATIC_DTABLEX2()`.
- Compression APIs: `HUF_optimalTableLog()`, `HUF_buildCTable_wksp()`, `HUF_writeCTable_wksp()`, `HUF_compress1X_usingCTable()`, `HUF_compress4X_usingCTable()`, and the `*_repeat()` variants.
- Decompression APIs: `HUF_readStats()`, `HUF_readStats_wksp()`, `HUF_readCTable()`, `HUF_readDTableX1_wksp()`, `HUF_readDTableX2_wksp()`, `HUF_decompress1X_usingDTable()`, `HUF_decompress4X_usingDTable()`, and `HUF_selectDecoder()`.
- Behavioral enums: `HUF_flags_e` for BMI2/optimal-depth/repeat/asm/fast-loop policy and `HUF_repeat` for table reuse state.
- Table metadata: opaque `HUF_CElt`, concrete `HUF_DTable`, and `HUF_CTableHeader`.

## Control flow
- The documented compression sequence is: count symbols with FSE helpers, optionally refine `tableLog`, build a Huffman table, serialize it, and encode one or four streams using the prepared table.
- The `*_repeat()` APIs add a branching decision point where the codec may reuse a previous table or rebuild one based on validity and size tradeoffs.
- Decompression is described as a three-stage pipeline: choose X1 vs X2 decoder, rebuild the decoding table from serialized weights/statistics, then decode one or four segments.
- `HUF_readStats[_wksp]()` is the foundational reader for serialized tree information; both CTable and DTable rebuild paths depend on it.
- `HUF_selectDecoder()` centralizes the heuristic choice between X1 and X2 decoders based on precomputed metrics from compressed and destination sizes.

## Dependencies
- `zstd_deps.h` contributes platform-sized types.
- `mem.h` contributes `U32`, `U64`, and byte-sized aliases used in public types and workspace macros.
- `fse.h` is included in static-linking mode because HUF table serialization and deserialization reuse FSE machinery and workspace formulas.

## Integration points
- HUF sits directly above FSE in the entropy stack: it uses FSE-based symbol statistics and count serialization helpers while exposing its own table and decoding APIs to zstd block logic.
- Build-time flags in `HUF_flags_e` integrate with CPU feature detection and assembly gating elsewhere in the common layer.
- The X1/X2 split and single-stream vs four-stream APIs let higher-level callers choose between compactness and throughput depending on block structure.

## Risks
- The header publishes many workspace-size and alignment requirements; misuse by callers is a likely failure mode because the advanced API assumes correctly sized external scratch buffers.
- Several features are controlled by flags rather than separate entry points, so an invalid flag combination can silently select slower or less-tested paths.
- Opaque `HUF_CElt` intentionally hides layout details; consumers that cast or inspect it directly would be fragile against implementation changes.
- Decoder selection and repeat-table reuse are heuristic/policy-driven, so behavioral regressions can appear as performance or compression-ratio changes rather than outright correctness failures.

## Test/build signals
- The header contains hard compile-time guards such as `HUF_TABLELOG_MAX <= HUF_TABLELOG_ABSOLUTEMAX`.
- Workspace macros like `HUF_WORKSPACE_SIZE`, `HUF_CTABLE_WORKSPACE_SIZE`, `HUF_READ_STATS_WORKSPACE_SIZE`, and `HUF_DECOMPRESS_WORKSPACE_SIZE` are explicit contracts that should be matched by allocation and boundary tests.
- The presence of optional X1/X2 and BMI2-oriented APIs indicates that useful build coverage includes both decoder variants and multiple CPU-feature configurations.
