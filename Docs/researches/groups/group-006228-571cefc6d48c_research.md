## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfCorrelator.h`
- Purpose: declares the abstraction that reconstructs raw instrumentation profile records from either debug info or embedded binary metadata, mainly to make raw profiles usable when direct in-memory section layout is unavailable.
- Important symbols: `InstrProfCorrelator::ProfCorrelatorKind` selects `DEBUG_INFO` vs `BINARY`; `Context` caches section bounds, raw section pointers, Mach-O fixups, and endianness; `InstrProfCorrelatorImpl<IntPtrT>` materializes `RawInstrProf::ProfileData<IntPtrT>` and names; `DwarfInstrProfCorrelator` walks DWARF probe DIEs; `BinaryInstrProfCorrelator` reads profile/name sections directly.
- Dependencies/config: tightly coupled to `llvm/Object`, `DWARFContext`, `BuildIDFetcher`, `InstrProf.h`, and YAML traits; 32-bit vs 64-bit pointer width is encoded by `InstrProfCorrelatorKind { CK_32Bit, CK_64Bit }`.
- Integration role: used by readers to synthesize `ProfileData`/names buffers so raw profile readers can parse counts as if the original runtime image were present.
- Risks: correctness depends on address fixups, byte swapping, and accurate section boundaries; duplicate `CounterOffset` handling via `DenseSet` suggests collision/dedup concerns; debug-info correlation can miss probes if annotations or DIE shape differ.
- Study notes: follow `Context::get`, `addDataProbe`, `correlateProfileDataImpl`, and the DWARF probe annotations (`Function Name`, `CFG Hash`, `Num Counters`) because they define the correlation contract.

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfData.inc`
- Purpose: macro-driven shared ABI definition for instrumentation profiling runtime/compiler/tooling, covering per-function records, raw header layout, coverage map records, section names, value profiling serialization, and memop bucketing helpers.
- Important symbols/config: `INSTR_PROF_RAW_VERSION 10`, `INSTR_PROF_INDEX_VERSION 13`, `INSTR_PROF_COVMAP_VERSION 6`; profile variant bits like `VARIANT_MASK_IR_PROF`, `VARIANT_MASK_DBG_CORRELATE`, `VARIANT_MASK_MEMPROF`, `VARIANT_MASK_TEMPORAL_PROF`; section-name macros for ELF/Mach-O/COFF; `ValueProfRecord`/`ValueProfData`; `InstrProfValueData`; `INSTR_PROF_RAW_MAGIC_{32,64}`.
- Dependencies/config: deliberately includable under different activation macros to emit struct fields, LLVM IR constants, serializers, and runtime helpers from one source of truth.
- Integration role: this file is the core schema boundary between compiler-generated instrumentation, compiler-rt runtime dumping, and LLVM host-side readers/writers.
- Risks: any field reorder/add/remove is ABI and on-disk format sensitive; duplicated copy in compiler-rt must stay synced; variant bits and section-name macros must match reader/writer/runtime logic exactly.
- Study notes: start with `INSTR_PROF_DATA`, `INSTR_PROF_RAW_HEADER`, `VALUE_PROF_KIND`, and `INSTR_PROF_COMMON_API_IMPL`; the memop helpers at the end define observable bucket semantics for `IPVK_MemOPSize`.

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfReader.h`
- Purpose: declares all major instrumentation-profile readers: text, raw runtime dump, indexed binary, plus indexed MemProf support.
- Important symbols: `InstrProfReader` base API (`readHeader`, `readNextRecord`, profile-kind queries, lazy symtab); `InstrProfIterator`; `TextInstrProfReader`; `RawInstrProfReader<IntPtrT>` with raw-header parsing, counter/name/bitmap/value-data pointers, build-id correlation, temporal traces; `InstrProfLookupTrait` for on-disk hash-table decoding; `InstrProfReaderIndex` abstraction; `IndexedInstrProfReader`; `IndexedMemProfReader`.
- Dependencies/config: depends on `InstrProf.h`, correlator support, `OnDiskHashTable`, endian helpers, `MemProf*`, `DataAccessProf`, `ProfileSummary`, `BuildID`.
- Integration role: central entry point for profile consumers (`llvm-profdata`, `llvm-cov`, compiler profile use); factory `create(...)` dispatches by buffer/path and optional correlator/build-id fetcher.
- Risks: raw readers must keep section deltas and pointer arithmetic consistent; format-version/variant interpretation is spread across raw and indexed paths; lazy symtab construction is intentionally expensive and easy to misuse in compiler paths.
- Study notes: the most format-sensitive pieces are `RawInstrProfReader` header fields (`CountersDelta`, `BitmapDelta`, `NamesDelta`), `InstrProfLookupTrait::ReadData`, and indexed-reader summary/memprof loading.

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProfWriter.h`
- Purpose: declares the indexed instrumentation profile writer and merge engine, including temporal traces, binary IDs, vtable names, and MemProf/data-access payloads.
- Important symbols: `InstrProfWriter::FunctionData` maps function name to hash-keyed `InstrProfRecord`; `addRecord`, `mergeRecordsFromWriter`, `write`, `writeText`, `writeBuffer`; `mergeProfileKind` enforces compatibility; writer state includes `ProfileKind`, `BinaryIds`, `VTableNames`, `memprof::IndexedMemProfData`, `MemProfSummaryBuilder`, temporal trace reservoir controls, and `WritePrevVersion`.
- Dependencies/config: uses `InstrProf.h`, `IndexedMemProfData`, `MemProfSummaryBuilder`, `DataAccessProf`, LLVM object build IDs, random generator for optional test-only MemProf hotness.
- Integration role: this is the aggregation/output side complement to `InstrProfReader`; it owns merging semantics and emits the indexed format consumed by compiler tools.
- Risks: merging incompatible profile kinds is explicitly rejected; forward-compat mode (`WritePrevVersion`) suppresses newer fields; mutation-heavy ownership patterns around MemProf records and writer traits can be easy to misuse.
- Study notes: focus on `mergeProfileKind`, binary-id/vtable-name handling, and the distinction between sparse output, text output, and indexed binary output.

## `sources/llvm-project/llvm/include/llvm/ProfileData/ItaniumManglingCanonicalizer.h`
- Purpose: declares a canonicalizer that groups equivalent Itanium mangling fragments so differently-built binaries can still match symbol-based data such as profiles.
- Important symbols: `EquivalenceError` reports invalid or too-late equivalence insertion; `FragmentKind` distinguishes name/type/encoding fragments; `addEquivalence`, `canonicalize`, and `lookup` are the public API; canonical keys are opaque `uintptr_t`.
- Dependencies/config: minimal surface, only `StringRef` and ABI export; implementation is hidden behind `Impl`.
- Integration role: likely used by remapping/profile-lookup layers that need stable cross-toolchain name equivalence without rewriting all mangled names.
- Risks: lifetimes of passed mangling strings must outlive the canonicalizer; `ManglingAlreadyUsed` means equivalences are order-sensitive once canonicalization has begun.
- Study notes: this header is contract-heavy and implementation-light; the most important practical detail is that canonicalization can fail with `Key()` on invalid manglings.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MIBEntryDef.inc`
- Purpose: single macro list defining the ordered MemInfoBlock fields used by both LLVM and compiler-rt.
- Important symbols: fields span allocation counts, access/lifetime stats, CPU locality stats, type id, density metrics, and histogram metadata/pointer; numeric tags (`AllocCount = 1` ... `AccessHistogram = 27`) are stable schema identifiers.
- Dependencies/config: consumed by `MemProf.h` and `MemProfData.inc` to generate enums, structs, serializers, YAML, getters/setters, and comparisons.
- Integration role: it is the schema spine for memprof metadata; field order and tags drive portable serialization.
- Risks: changing tags/order/types is schema-sensitive across runtime, indexed profiles, YAML, and host readers; `AccessHistogram` being `uintptr_t` makes raw in-memory representation host-layout-dependent.
- Study notes: treat this as the authoritative field inventory for memprof statistics.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProf.h`
- Purpose: defines the in-memory and indexed MemProf data model, schema handling, serialization traits, and on-disk hash-table adapters.
- Important symbols: `IndexedVersion` (`Version2`..`Version4`); `Meta` enum generated from `MIBEntryDef.inc`; `PortableMemInfoBlock` for schema-aware partial serialization/deserialization; `Frame`; `IndexedAllocationInfo`; `IndexedMemProfRecord`; inline `MemProfRecord`; `getGUID`; on-disk traits `RecordLookupTrait`, `RecordWriterTrait`, `Frame*Trait`, `CallStack*Trait`; `LineLocation` and `CallEdgeTy`.
- Dependencies/config: depends on `MemProfData.inc` for raw runtime structs, `GlobalValue::GUID`, endian helpers, YAML hooks, and LLVM dense/small containers.
- Integration role: shared foundation for memprof readers, writers, summary builders, radix-tree encoding, and YAML conversion.
- Risks: schema-aware access uses assertions, so callers must only read/set fields present in `Schema`; symbol names in `Frame` are intentionally non-serialized and can diverge from GUID-only identity; versioned serialization paths must stay aligned with readers.
- Study notes: `PortableMemInfoBlock` is the key abstraction here; understand its schema bitset, then read `IndexedMemProfRecord::{serialize,deserialize,toMemProfRecord}` and the writer/lookup traits.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfCommon.h`
- Purpose: declares small common utilities for memprof classification and context hashing.
- Important symbols: `getAllocType(...)` maps lifetime/access metrics to an `AllocationType`; `computeFullStackId(ArrayRef<Frame>)` hashes an inline call stack.
- Dependencies/config: relies on `ModuleSummaryIndex.h` for `AllocationType` and on `Frame` from memprof types.
- Integration role: used where memprof records need consistent hot/cold classification or deduplication of equivalent contexts across modules.
- Risks: none visible in header beyond the obvious dependency on consistent `Frame` ordering/content for stable stack IDs.
- Study notes: this file is API-only; the real behavior lives in implementation not shown.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfData.inc`
- Purpose: shared raw MemProf runtime/binary-format definition for compiler-rt and LLVM host tools.
- Important symbols/config: `MEMPROF_RAW_MAGIC_64`, `MEMPROF_RAW_VERSION 5`, supported versions `{3,4,5}`, `MEMPROF_BUILDID_MAX_SIZE 32`; packed `Header`, `SegmentEntry`, and raw `MemInfoBlock`; histogram helpers `encodeHistogramCount`/`decodeHistogramCount`; compression constants `MantissaBits 12`, `ExponentBits 4`.
- Dependencies/config: includes `MIBEntryDef.inc`; uses packed layout and raw pointers/`uintptr_t` because this models runtime memory dumps.
- Integration role: raw memprof readers parse exactly these structs before converting to indexed/portable forms.
- Risks: packed structs and embedded `uintptr_t` make host/target/layout assumptions critical; `MemInfoBlock::Merge` mutates histogram ownership semantics by reusing the longer histogram pointer; raw-version compatibility matters because old runtime profiles remain supported.
- Study notes: focus on `Header`, `SegmentEntry`, `MemInfoBlock` construction/merge, and the histogram compaction format because these determine raw profile decoding.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfRadixTree.h`
- Purpose: declares helpers for converting memprof call-stack tables between map form and a compact radix-tree array representation.
- Important symbols: converters `FrameIdConverter`, `CallStackIdConverter`, `LinearFrameIdConverter`, `LinearCallStackIdConverter`; `CallerCalleePairExtractor`; `IndexedCallstackIdConverter`; `FrameStat`; `computeFrameHistogram`; `CallStackRadixTreeBuilder<FrameIdTy>`.
- Dependencies/config: uses `IndexedMemProfData`, `MemProf.h`, `BitVector`, endian helpers, and templating to work over hashed or linear frame IDs.
- Integration role: space optimization for indexed memprof serialization; readers decode linearized call-stack arrays back to inline `Frame` vectors, and callers can extract caller/callee relations from the compact structure.
- Risks: encoding uses negative `LinearFrameId` values as parent jumps, so signedness assumptions are subtle; traversal correctness depends on exact offset math and leaf-to-root ordering conventions.
- Study notes: the long comment describing the radix-array format is the key spec; study `LinearCallStackIdConverter` and `CallerCalleePairExtractor` to understand on-disk traversal.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfReader.h`
- Purpose: declares readers for MemProf profiles from raw binary and YAML sources, plus a base iterator-oriented reader over already-indexed memprof data.
- Important symbols: base `MemProfReader` exposes `InstrProfKind::MemProf`, iteration over `(GUID, MemProfRecord)`, and `takeMemProfData`; `RawMemProfReader` handles raw binary parsing, symbolization, stack filtering, and mapping raw contexts into function records; `YAMLMemProfReader` parses YAML and optional data-access profiles.
- Dependencies/config: depends on `InstrProfReader` iterator template, symbolization (`SymbolizableModule`, `LLVMSymbolizer`), object binaries, raw memprof structs, radix-tree helpers, and indexed memprof containers.
- Integration role: bridges external/raw memprof inputs into the common indexed/in-memory representation used by LLVM tooling.
- Risks: raw reader correctness depends on build-id segment filtering, address-to-module-offset mapping, and pruning unsymbolizable/runtime frames; dropping entries whose full call stack is pruned can change observed profile coverage.
- Study notes: the main flow is `readRawProfile` -> `setupForSymbolization` -> `symbolizeAndFilterStackFrames` -> `mapRawProfileToRecords`; note the optional `KeepSymbolName` path for preserving names alongside GUIDs.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfSummary.h`
- Purpose: declares the summarized aggregate view of indexed MemProf data, including optional data-access-profile-derived statistics.
- Important symbols: immutable counts for total/cold/hot contexts and max cold/warm/hot sizes; `NumSummaryFields = 6` for serialization compatibility; `printSummaryYaml`, `write`, `deserialize`, `buildDataAccessSummary`.
- Dependencies/config: uses `DataAccessProf.h`, `InstrProf.h`, and `ProfOStream`; comment explicitly notes summary field count enables limited backward/forward compatibility without bumping indexed version.
- Integration role: emitted into indexed memprof payloads and consumed by tools needing whole-profile summary metrics.
- Risks: only some fields are serialized per current contract; data-access summary is currently built post hoc rather than serialized directly, so behavior may depend on available side data.
- Study notes: the compatibility strategy around `NumSummaryFields` is the main design point.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfSummaryBuilder.h`
- Purpose: declares the accumulator that builds `MemProfSummary` from raw or indexed memprof records.
- Important symbols: `Contexts` deduplicates full context IDs; `addRecord(const IndexedMemProfRecord &)`, `addRecord(const MemProfRecord &)`, and `getSummary()`; tracked aggregates are max total sizes by temperature and counts of total/cold/hot contexts.
- Dependencies/config: uses `MemProf.h` and `MemProfSummary.h`.
- Integration role: owned by `InstrProfWriter` while merging profiles so summary emission stays incremental.
- Risks: deduplication is essential because inline instances duplicate MIBs across functions; incorrect full-stack IDs would skew counts.
- Study notes: implementation not shown, but the header makes clear that summary building is context-based rather than record-count-based.

## `sources/llvm-project/llvm/include/llvm/ProfileData/MemProfYAML.h`
- Purpose: YAML schema and trait definitions for serializing/deserializing MemProf records, frames, GUIDs, portable MIBs, and data-access profiles.
- Important symbols: `GUIDHex64` strong typedef with hex-or-function-name parsing; `GUIDMemProfRecordPair`; `YamlDataAccessProfData`; top-level `AllMemProfData`; YAML `MappingTraits` for `Frame`, `PortableMemInfoBlock`, `AllocationInfo`, `CallSiteInfo`, `DataAccessProfRecord`, and sequences.
- Dependencies/config: uses `YAMLTraits`, `Format`, `DataAccessProf.h`, `MemProf.h`; deserialization accepts function names where GUID hex is normally expected by calling `memprof::getGUID`.
- Integration role: enables YAML-based tests, text interchange, and `YAMLMemProfReader`.
- Risks: `PortableMemInfoBlock` trait reaches into private state (`Schema`, field members) as a friend, so schema maintenance must stay synchronized; YAML input allows both hash and symbol forms, which can hide ambiguity if names hash unexpectedly.
- Study notes: the normalization helper classes for `Frame` and `CallSiteInfo` are the critical pieces that adapt GUID presentation without changing core structs.

## `sources/llvm-project/llvm/include/llvm/ProfileData/PGOCtxProfReader.h`
- Purpose: declares the reader and mutable in-memory tree model for contextual PGO profiles stored as LLVM bitstreams.
- Important symbols: `PGOCtxProfContext` stores `GUID`, counter vector, optional root entry count, optional flat-profile residue (`Unhandled`), and nested callsite->target maps; intrusive-list helper `internal::IndexNode`; `PGOCtxProfile` bundles contextual and flat profiles; `PGOCtxProfileReader` parses blocks/records and returns `PGOCtxProfile`; `convertCtxProfToYaml`.
- Dependencies/config: depends on `BitstreamReader`, `PGOCtxProfWriter.h` block/record IDs, `GlobalValue::GUID`, and STL `map`.
- Integration role: reader-side counterpart for contextual iFDO profiles, providing a tree suitable for later IPO mutation/inlining-aware consumption.
- Risks: context tree structure is encoded via nested bitstream blocks, so parser must tolerate unknown/optional records carefully; intrusive `IndexNode` move/destruct semantics are subtle and intentionally manage per-function preorder indexes.
- Study notes: `PGOCtxProfContext` is the core data structure; pay attention to `RootEntryCount`/`Unhandled` invariants and the `getOrEmplace`/`ingest*` APIs for tree mutation.

## `sources/llvm-project/llvm/include/llvm/ProfileData/PGOCtxProfWriter.h`
- Purpose: declares the bitstream writer for contextual profiles and the on-disk block/record IDs that define the format.
- Important symbols/config: record IDs (`Version`, `Guid`, `CallsiteIndex`, `Counters`, `TotalRootEntryCount`); block IDs (`ProfileMetadataBlockID`, `ContextsSectionBlockID`, `ContextRootBlockID`, `ContextNodeBlockID`, `FlatProfilesSectionBlockID`, `FlatProfileBlockID`, `UnhandledBlockID`); `PGOCtxProfileWriter` methods for context and flat sections; constants `CurrentVersion = 4`, `CodeLen = 2`, `VBREncodingBits = 6`, `ContainerMagic = "CTXP"`.
- Dependencies/config: uses `BitstreamWriter`, `CtxInstrContextNode.h`, and `StringExtras`.
- Integration role: authoritative format producer for the reader above; it defines how nested contexts and flat profiles are serialized into bitstream blocks.
- Risks: format is structurally versioned but also allows additive new records, so reader/writer compatibility hinges on block/record discipline; destructor closes the outer block, so stream lifetime/order matters.
- Study notes: the large format comment is the main spec; the distinction between contextual section and flat section, and between root vs non-root contexts, is the first thing to internalize.

## `sources/llvm-project/llvm/include/llvm/ProfileData/ProfileCommon.h`
- Purpose: common summary-building APIs shared by instrumentation and sample profiling.
- Important symbols: global tuning flags (`UseContextLessSummary`, `ProfileSummaryCutoffHot`, `ProfileSummaryCutoffCold`, working-set thresholds, explicit hot/cold counts); `ProfileSummaryBuilder` with count-frequency histogram and detailed-summary computation; `InstrProfSummaryBuilder`; `SampleProfileSummaryBuilder`.
- Dependencies/config: depends on `ProfileSummary.h`, `InstrProf.h`, `SampleProf.h`, and LLVM command-line options.
- Integration role: shared logic for turning raw profile counts into `ProfileSummary` objects consumed by optimization heuristics.
- Risks: summary behavior can be affected by command-line globals rather than file-local state; count aggregation is percentile-based, so correctness depends on frequency bookkeeping in descending-count order.
- Study notes: visible implementation is minimal, but `addCount` and the builder fields show the core model: total counts, maxima, function counts, and percentile cutoffs derived from count histograms.
