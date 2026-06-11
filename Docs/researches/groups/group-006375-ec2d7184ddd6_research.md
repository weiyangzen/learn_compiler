## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMapping.cpp`
Purpose: turns decoded coverage mapping records plus profile counts/bitmaps into queryable `CoverageData`, including branch regions, MC/DC records, file/function/expansion views, and line/segment iteration.

- Important symbols: `CounterExpressionBuilder` canonicalizes/simplifies counter-expression DAGs; `CounterMappingContext::evaluate` and `getMaxCounterID` iteratively evaluate counters without recursion; `MCDCRecord::findIndependencePairs`, `mcdc::TVIdxBuilder`, and `MCDCRecordProcessor` derive executed/not-executed MC/DC test vectors from branch metadata plus runtime bitmap.
- Loading path: `CoverageMapping::loadFunctionRecord` resolves function name prefixes, pulls counts/bitmap from `IndexedInstrProfReader`, handles hash mismatches/unknown functions, and builds a `FunctionRecord` through `CountedRegionEmitter`.
- Region emission: `CountedRegionEmitter` walks `MappingRegions` following expansion nesting, caches evaluated counters, closes `MCDCDecisionRegion` + `MCDCBranchRegion` groups into `MCDCRecord`s, then emits `CountedRegion`s in original mapping order.
- Query/build path: `SegmentBuilder` sorts nested regions, merges identical ranges carefully by region kind, and emits `CoverageSegment`s; `MergeableCoverageData` aggregates per-file/per-function regions, branches, expansions, and MC/DC; `getCoverageForFile`, `getCoverageForFunction`, and `getCoverageForExpansion` are the main public projections.
- Dependencies/integration: consumes `CoverageMappingReader` output and optional `IndexedInstrProfReader` counts/bitmaps; uses object build IDs, VFS/file loading, and LLVM `Error` flow; this is the main bridge from raw profile/mapping data to renderer-facing coverage objects.
- Risks/study notes: version-specific bitmap sizing/indexing (`IsVersion11` for pre-v12 profiles) is easy to get wrong; filename lookups are hash-accelerated but intentionally “imprecise” and need record-side filtering; malformed per-function data is downgraded to warnings in `loadFunctionRecord`, so callers may silently miss regions; counter evaluation and count aggregation use signed/unsigned arithmetic with overflow assumptions not explicitly guarded.

## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMappingReader.cpp`
Purpose: parses serialized coverage mapping data from raw buffers, testing blobs, object files, archives, and universal binaries into `CoverageMappingRecord`s.

- Important symbols: `RawCoverageReader` provides ULEB128/size/string primitives; `RawCoverageFilenamesReader` decodes filename tables, optionally zlib-decompresses them, and resolves relative paths against `CompilationDir`/embedded CWD for newer formats.
- Mapping decode: `RawCoverageMappingReader::decodeCounter`, `readMappingRegionsSubArray`, and `read` parse expressions, region kinds, branch/MC/DC payloads, source ranges, and then propagate counters into `ExpansionRegion`s by repeated passes.
- Function-record decode: `CovMapFuncRecordReader` and `VersionedCovMapFuncRecordReader` abstract format-version differences, deduplicate ODR-like duplicate function records by function name ref, and replace dummy mappings with real ones when both exist.
- Binary ingestion: `lookupSections`, `lookupAllocatableSection`, `loadBinaryFormat`, and `BinaryCoverageReader::create` handle ELF/COFF/Mach-O/Wasm differences, archive recursion, universal-binary arch selection, section alignment, COFF’s extra leading byte, and the special testing format.
- Public integration role: `BinaryCoverageReader::readNextRecord` replays one decoded mapping into `CoverageMappingRecord` fields expected by `CoverageMapping.cpp`; this file is the low-level parser for all coverage-map producers.
- Risks/study notes: many malformed-size checks are version-sensitive; filename-hash collisions in v4+ invalidate a `FilenameRange`, effectively suppressing those mappings; Wasm/unaligned sections are copied for 8-byte alignment; Mach-O universal inputs require a valid `-arch`; MC/DC branch parameter encoding stores signed IDs as “value + 1”, so off-by-one mistakes matter.

## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMappingWriter.cpp`
Purpose: serializes filenames, counters/expressions, regions, and test-only coverage bundles back into LLVM’s coverage mapping format.

- Important symbols: `CoverageFilenamesSectionWriter::write` emits filename tables with optional zlib compression; `CounterExpressionsMinimizer` keeps only expressions actually referenced by emitted regions and remaps expression IDs.
- Encoding rules: `encodeCounter` packs counter kind plus expression op into tag bits; `CoverageMappingWriter::write` sorts regions deterministically, emits virtual-file mapping, minimized expressions, then region subarrays grouped by `FileID`.
- Region serialization: `CoverageMappingWriter::write` has distinct encodings for `CodeRegion`, `GapRegion`, `ExpansionRegion`, `SkippedRegion`, `BranchRegion`, `MCDCBranchRegion`, and `MCDCDecisionRegion`, including the packed expansion bit and MC/DC parameter payloads.
- Testing support: `TestingFormatWriter::write` emits the special in-memory test container with magic, version, profile-name blob, aligned coverage mapping data, and aligned coverage-record data.
- Dependencies/integration: symmetric counterpart to `CoverageMappingReader.cpp`; relies on `InstrProf` globals such as `DoInstrProfNameCompression`, zlib availability, and LEB128 helpers.
- Risks/study notes: writer correctness depends on sort order and the invariant that every `FileID` has at least one region; `ExpansionRegion` requires zero count and packs `ExpandedFileID` into tag bits; MC/DC parameter emptiness is only assert-checked; this code is a good place to study the exact wire format.

## `sources/llvm-project/llvm/lib/ProfileData/DataAccessProf.cpp`
Purpose: stores, canonicalizes, serializes, and deserializes data-access profile records used by MemProf v4, keyed by canonical symbol names or string-literal hashes.

- Important symbols: `saveStringToMap` interns strings with stable indices; `getCanonicalName` normalizes symbol names through `InstrProfSymtab::getCanonicalName`; `DataAccessProfData::setDataAccessProfile`, `getProfileRecord`, `isKnownColdSymbol`, and `addKnownSymbolWithoutSamples` are the main mutators/query APIs.
- Serialization layout: `serializeSymbolsAndFilenames` writes sampled-symbol strings plus known-cold symbols as one compressed string blob; `serialize` then writes cold hash set, record count, per-record symbol ID / literal flag / access count / source locations.
- Deserialization: `deserialize`, `deserializeSymbolsAndFilenames`, and `deserializeRecords` rebuild interned strings, cold-symbol sets, cold-hash sets, and profile records from little-endian fields.
- Dependencies/integration: tied to MemProf and InstrProf utilities, especially name canonicalization and compressed-string helpers; `IndexedMemProfData.cpp` is the visible consumer for v4 payload embedding.
- Risks/study notes: duplicate symbols are rejected instead of aggregated, so callers must pre-merge counts; `getProfileRecord` suppresses canonicalization failure for empty names; deserialization assumes encoded IDs index into the reconstructed string vector correctly, with little defensive validation at the location-record level.

## `sources/llvm-project/llvm/lib/ProfileData/ETMTraceDecoder.cpp`
Purpose: wraps OpenCSD to decode Arm ETM instruction trace into executed instruction ranges reported through an `ETMDecoder::Callback`.

- Important symbols: `ETMTraceConfig` derives an OpenCSD ETMv4 configuration from the target `Triple` and CoreSight trace ID; `ETMDecoderImpl::initialize` builds/configures the decoder tree; the static `processTrace` callback translates `OCSD_GEN_TRC_ELEM_INSTR_RANGE` elements into inclusive address ranges.
- Binary mapping: `mapELFSegments` scans ELF program headers and registers executable `PT_LOAD` regions with OpenCSD so trace addresses can be resolved against the input binary.
- Decode loop: `ETMDecoderImpl::processTrace` resets the decoder, feeds trace bytes incrementally, flushes on `OCSD_RESP_WAIT`, resynchronizes by skipping a byte on stalls, and ends with `OCSD_OP_EOT`.
- Dependencies/integration: requires `HAVE_OPENCSD`; depends on LLVM object-file support and ARM target parsing; likely feeds profile-generation tooling via the callback interface rather than coverage mapping.
- Risks/study notes: support is explicitly limited to Arm M-profile ETM targets with parsed arch version 7/8; only ELF executable segments are mapped; stall recovery intentionally drops bytes to regain sync; fatal decoder errors are collapsed into generic strings, so diagnosing trace corruption may require OpenCSD-level debugging.
- Fallback behavior: without OpenCSD, `ETMDecoder::create` always returns `"OpenCSD not enabled."`

## `sources/llvm-project/llvm/lib/ProfileData/GCOV.cpp`
Purpose: reads `.gcno` / `.gcda`, reconstructs block and arc counts, and emits gcov-compatible annotated source or intermediate output.

- Important symbols: `GCOVFile::readGCNO` and `readGCDA` parse versioned gcov tags into `GCOVFunction`, `GCOVBlock`, and `GCOVArc` graphs; `GCOVFunction::propagateCounts` reconstructs on-tree arc counts iteratively using flow conservation; `GCOVBlock::getCyclesCount` estimates loop execution by repeated cycle cancellation.
- Reporting path: `Context` collects per-function and per-source summaries, builds per-line counts, annotates source text, prints branch/function summaries, and generates output filenames via `mangleCoveragePath` / `getCoveragePath`.
- Version/config handling: many parse branches are version-gated (`V407`, `V408`, `V800`, `V900`, `V1200`); options control demangling, branch info, block info, path mangling, stdout/no-output/intermediate modes, and source-prefix stripping.
- Dependencies/integration: uses LLVM filesystem/path support, MD5 for hashed filenames, demangling, and debug output; this is LLVM’s gcov-format compatibility layer rather than the clang/llvm mapping pipeline above.
- Risks/study notes: `.gcda`/`.gcno` checksum mismatches are fatal; graph recovery assumes a reducible/spanning-tree-like structure and only partially guards bad input; path normalization and prefix stripping affect output identity; `printSummary` divides by `summary.lines` and branch totals without explicit zero guards for the line case, so empty-source edge cases are worth checking.

## `sources/llvm-project/llvm/lib/ProfileData/IndexedMemProfData.cpp`
Purpose: implements indexed MemProf serialization/deserialization for versions 2, 3, and 4, including frames, call stacks, records, optional data-access profiles, and summaries.

- Important symbols: `writeMemProfSchema`; `writeMemProfRecords`, `writeMemProfFrames`, `writeMemProfFrameArray`, `writeMemProfCallStacks`, and `writeMemProfCallStackArray`; versioned frontends `writeMemProfV2`, `writeMemProfV3`, `writeMemProfV4`, and dispatcher `writeMemProf`.
- Format evolution: v2 stores on-disk hash tables for records/frames/call stacks; v3 switches to radix-tree-based call-stack storage plus linear frame/call-stack IDs for denser lookup; v4 adds `DataAccessProfData` and `MemProfSummary` offsets/payloads.
- Layout management: writers reserve header fields, emit payloads/tables, then backpatch offsets with `ProfOStream::patch`; memory-heavy input `MapVector`s are explicitly `clear()`ed once their serialized form is emitted.
- Reader side: `IndexedMemProfReader::deserializeV2`, `deserializeRadixTreeBased`, and `deserialize` interpret the version header, reconstruct schema/table readers, set frame/callstack bases, size the radix tree, and optionally deserialize data-access profiles plus build summary data from them.
- Dependencies/integration: tightly coupled to `InstrProf`, `MemProf`, `MemProfRadixTree`, `OnDiskHashTable`, and `DataAccessProf`; this is the wire-format implementation behind indexed MemProf profile files.
- Risks/study notes: version-specific headers must match exactly; v3/v4 depend on consistent frame-histogram-driven ordering for linear IDs; v4 only treats data-access payload as present when its offset is after the record table; many structural invariants are assert-based rather than recoverable errors, so malformed inputs are better handled at a higher validation layer.
