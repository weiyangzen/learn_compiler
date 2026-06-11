## `sources/llvm-project/llvm/include/llvm/Passes/OptimizationLevel.h`

- Purpose: defines LLVM’s high-level optimization policy object as a tiny value type around a `SpeedLevel` integer, with canonical static instances `O0`..`O3`.
- Important symbols: `OptimizationLevel`, `isOptimizingForSpeed()`, `getSpeedupLevel()`, equality operators, and ABI-exported static constants `O0`, `O1`, `O2`, `O3`.
- Dependencies/config: only depends on `llvm/Support/Compiler.h` for `LLVM_ABI` and `<assert.h>` for constructor validation; valid speed levels are hard-limited to `0..3`.
- Integration role: this is the common optimization-level token passed into pass-pipeline builders and tuning logic elsewhere in `llvm/Passes`.
- Risks: only “speed” is modeled here; callers must not assume a richer policy space like size-optimization or debug-tuning beyond what surrounding APIs layer on top.
- Study notes: default construction yields level 2, so APIs taking a default-constructed `OptimizationLevel` implicitly mean “normal optimizing mode”, not `O0`.

## `sources/llvm-project/llvm/include/llvm/Passes/PassBuilder.h`

- Purpose: declares the new pass manager’s central pipeline-construction, analysis-registration, and textual-pipeline parsing interface.
- Important symbols/config:
  - `PipelineTuningOptions`: knobs like `LoopVectorization`, `SLPVectorization`, `LoopUnrolling`, `UnifiedLTO`, `MergeFunctions`, `InlinerThreshold`, `EagerlyInvalidateAnalyses`, `DevirtualizeSpeculatively`.
  - `PassBuilder`: owns `TargetMachine *TM`, tuning options, optional `PGOOptions`, `PassInstrumentationCallbacks *PIC`, and a VFS handle.
  - Pipeline builders: `buildPerModuleDefaultPipeline`, ThinLTO/LTO prelink and full pipelines, `buildO0DefaultPipeline`, `buildDefaultAAPipeline`.
  - Parsing APIs: `parsePassPipeline(...)`, `parseAAPipeline`, `parseRegAllocFilter`, plus `PipelineElement` as the parsed AST node.
  - Extension-point registration: many `register*EPCallback` methods for inserting passes into default pipelines.
- Dependencies: heavily tied to LLVM IR pass managers, CGSCC, loop and machine pass managers, PGO config, alias analysis, inlining, and VFS. This header is the pass-system integration hub.
- Integration role: external tools, frontends, targets, and plugins use this API to assemble default pipelines, register custom analyses/passes, and extend standard optimizer stages without rewriting the pipeline builder.
- Risks:
  - `O0` is explicitly invalid for many “optimization” builders; callers need to route to `buildO0DefaultPipeline`.
  - Textual pipeline parsing is permissive and adaptor-aware, so subtle nesting mistakes can still parse but run in a different manager context than expected.
  - Large callback surface means extension ordering matters; multiple registrants can interact in non-obvious ways.
- Study notes:
  - `checkParametrizedPassName` and `parsePassParameters` are the core helpers for `<...>` pass syntax.
  - `parseAnalysisUtilityPasses` is a reusable pattern for `require<analysis>` / `invalidate<analysis>` pseudo-passes.
  - No-op pass/analysis types at the end are test scaffolding for parser and pass-manager plumbing.

## `sources/llvm-project/llvm/include/llvm/Passes/StandardInstrumentations.h`

- Purpose: declares the standard in-tree pass-instrumentation suite used by the new pass manager for printing, timing, verification, CFG preservation checks, IR diffing, and crash reporting.
- Important symbols/config:
  - Instrumentation classes: `PrintIRInstrumentation`, `PrintPassInstrumentation`, `VerifyInstrumentation`, `TimeProfilingPassesHandler`, `PrintCrashIRInstrumentation`.
  - Change-reporting framework: `ChangeReporter`, `TextChangeReporter`, `IRChangedPrinter`, `IRChangedTester`, `InLineChangePrinter`, `DotCfgChangeReporter`.
  - CFG checking: `PreservedCFGCheckerInstrumentation` with `CFG` snapshots and `BBGuard` lifetime poisoning.
  - Aggregator: `StandardInstrumentations`, which owns all standard instrumentation objects and registers callbacks in one call.
- Dependencies: ties together IR, machine IR, debug metadata, pass timing, opt-bisect, sample-profile pseudo-probe verification, and command-line controlled diagnostics.
- Integration role: hooks into `PassInstrumentationCallbacks` to observe every pass transition; this is how `opt`/LLVM tooling surfaces before/after dumps, pass traces, verify-each behavior, and timing output.
- Risks:
  - Several utilities keep pre-pass snapshots/stacks; invalidation or deleted IR is explicitly handled, but the memory/runtime cost can be significant.
  - Some checkers are only meaningful under ABI-breaking checks or when module analysis managers are available.
  - Diff-based reporters only capture what their selected representation encodes; unchanged output does not guarantee identical hidden state.
- Study notes:
  - `ChangeReporter` is the main abstraction to understand first; specialized reporters differ mostly in IR serialization and comparison strategy.
  - `StandardInstrumentations` is the operational entry point; the rest are composable building blocks.

## `sources/llvm-project/llvm/include/llvm/Passes/TargetPassRegistry.inc`

- Purpose: macro-driven include fragment that generates target-specific pass-builder registration code from a `<Target>PassRegistry.def` file.
- Important symbols/config:
  - `GET_PASS_REGISTRY` must be defined before inclusion.
  - Macros `ADD_PASS`, `ADD_PASS_WITH_PARAMS`, `ADD_ANALYSIS_PASS` drive registration for module/function/loop/machine passes and analyses.
  - Also registers pass-name mappings into `PassInstrumentationCallbacks` for class-to-pipeline-name reporting.
- Dependencies: depends on `PassBuilder`, target-provided `.def` registry entries, and pass instrumentation support.
- Integration role: this is the codegen/template layer that lets each target hook its passes into textual pipeline parsing, analysis registration, and pass-name reporting without hand-writing repetitive boilerplate.
- Risks:
  - No include guard by design; accidental standalone inclusion is incorrect.
  - Registry macro categories must match pass kinds exactly; a mismatched entry would wire parsing/registration to the wrong manager type.
  - One callback appears to register `MACHINE_FUNCTION_PASS_WITH_PARAMS` against `FunctionPassManager`, so this area is worth verifying in implementation/tests when studying target machine-pass parsing.
- Study notes: read this as metaprogramming glue, not business logic; the actual pass inventory lives in the target `.def` file named by `GET_PASS_REGISTRY`.

## `sources/llvm-project/llvm/include/llvm/Plugins/PassPlugin.h`

- Purpose: defines the stable public interface for new-pass-manager plugins loaded from shared libraries.
- Important symbols/config:
  - `LLVM_PLUGIN_API_VERSION` currently `2`; loader rejects mismatches.
  - `PassPluginLibraryInfo`: `APIVersion`, `PluginName`, `PluginVersion`, `RegisterPassBuilderCallbacks`, `PreCodeGenCallback`.
  - `PassPlugin`: runtime wrapper with `Load`, metadata getters, and callback invokers.
  - Required C entrypoint: `llvmGetPassPluginInfo()`, weakly declared.
- Dependencies: uses `DynamicLibrary`, `Error`, `CodeGenFileType`, `PassBuilder`, `TargetMachine`, and `Module`.
- Integration role: this is the ABI contract between LLVM drivers/tools and third-party pass plugins; pass plugins extend pipelines through `PassBuilder` and optionally intercept pre-codegen.
- Risks:
  - API/ABI stability is version-gated only at the `PassPluginLibraryInfo` shape level; plugin authors must match LLVM’s exact expected struct layout and callback signatures.
  - `PreCodeGenCallback` can short-circuit default backend processing by returning `true`, so plugin behavior can replace normal codegen completely.
- Study notes: plugin authors primarily implement `llvmGetPassPluginInfo` and populate the registration callback; everything else is loader-side convenience.

## `sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/CoverageMapping.h`

- Purpose: defines LLVM’s source-coverage data model, on-disk record layouts, evaluation logic for counters/MC/DC, and the high-level `CoverageMapping` query API consumed by tools like `llvm-cov`.
- Important symbols/config:
  - Error model: `coveragemap_error`, `CoverageMapError`.
  - Counter system: `Counter`, `CounterExpression`, `CounterExpressionBuilder`, `CounterMappingContext`.
  - Region model: `CounterMappingRegion` with region kinds for code, expansions, skipped code, gaps, branches, MC/DC decision/branch regions.
  - Evaluated data: `CountedRegion`, `FunctionRecord`, `ExpansionRecord`, `CoverageSegment`, `CoverageData`.
  - MC/DC: `MCDCRecord`, nested `TestVector`, and `mcdc::TVIdxBuilder`.
  - Query façade: `CoverageMapping`, `FunctionRecordIterator`, `InstantiationGroup`, `LineCoverageStats`, `LineCoverageIterator`.
  - Binary layout/ABI structs: `CovMapFunctionRecordV1/V2/V3`, `CovMapHeader`, `CovMapVersion`, testing-format magic/version, `CovMapTraits`.
- Dependencies: deep coupling with instrumentation profiles (`InstrProf.h`), object/build IDs, VFS, endian helpers, and MC/DC parameter types.
- Integration role: this header is the semantic bridge from encoded frontend-emitted coverage maps plus runtime profile counts to file/function/line/branch coverage views.
- Risks:
  - Multiple format versions and packed structs mean layout/endian/alignment mistakes are high-impact.
  - Coverage filename lookup is intentionally hash-imprecise (`FilenameHash2RecordIndices`); callers must tolerate collisions.
  - Branch and MC/DC semantics are more complex than simple line counts; tools that ignore `BranchRegion`/decision records will under-report fidelity.
- Study notes:
  - The abstraction layers are: encoded records -> `CounterMappingRegion`/expressions -> `CounterMappingContext::evaluate` -> `FunctionRecord`/`CoverageData`.
  - `CovMapVersion` comments are a concise change log for format evolution and are worth reading first.

## `sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/CoverageMappingReader.h`

- Purpose: declares format-agnostic and binary/raw readers that decode coverage mapping records into `CoverageMappingRecord` objects.
- Important symbols/config:
  - `CoverageMappingRecord`: decoded function name, hash, filenames, expressions, mapping regions.
  - Iteration API: `CoverageMappingReader` + `CoverageMappingIterator`.
  - Raw readers: `RawCoverageReader`, `RawCoverageMappingDummyChecker`, `RawCoverageMappingReader`, `RawCoverageFilenamesReader`.
  - Binary reader: `BinaryCoverageReader` with `ProfileMappingRecord`, storage for object-backed buffers, symtab, filenames, expressions, and regions.
- Dependencies: uses `CoverageMapping.h`, `InstrProf.h`, `MemoryBuffer`, object/build-id support through downstream creation routines.
- Integration role: translates object-file sections or raw mapping blobs into the uniform in-memory coverage-record representation consumed by `CoverageMapping::load`.
- Risks:
  - `CoverageMappingIterator` defers read errors until dereference and calls `llvm_unreachable` in its destructor if an error remains unconsumed; iterator clients must handle `Expected` results properly.
  - Reader instances hold backing storage solely to preserve lifetime of section data/StringRefs; misuse after destruction would invalidate references.
- Study notes: `BinaryCoverageReader::create...` is the key entry for object-backed coverage; raw readers exist to decode compact ULEB/string-encoded payloads inside those records.

## `sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/CoverageMappingWriter.h`

- Purpose: declares writers for encoded coverage filenames sections, encoded mapping payloads, and the testing-format wrapper.
- Important symbols/config:
  - `CoverageFilenamesSectionWriter::write(raw_ostream&, bool Compress=true)`.
  - `CoverageMappingWriter`: writes encoded mapping data from virtual file mapping, counter expressions, and mutable region array.
  - `TestingFormatWriter`: emits the synthetic coverage testing format with explicit version selection.
- Dependencies: relies on `CoverageMapping.h` data structures and `raw_ostream`.
- Integration role: this is the serialization side matching the coverage readers and on-disk format definitions in `CoverageMapping.h`.
- Risks:
  - `CoverageMappingWriter` takes `MutableArrayRef<CounterMappingRegion>` rather than const regions, implying emission may normalize or rewrite region data in-place.
  - Filename compression behavior must match reader expectations and profile/runtime tooling.
- Study notes: small header, but format correctness depends on exact symmetry with `CoverageMappingReader` and `CovMapVersion` semantics.

## `sources/llvm-project/llvm/include/llvm/ProfileData/Coverage/MCDCTypes.h`

- Purpose: defines the compact type system for MC/DC-specific metadata attached to coverage regions.
- Important symbols/config:
  - `ConditionID`, `ConditionIDs`.
  - `DecisionParameters`: `BitmapIdx`, `NumConditions`.
  - `BranchParameters`: condition `ID` and `{FalseID, TrueID}` relation set.
  - `Parameters`: `std::variant<std::monostate, DecisionParameters, BranchParameters>`.
  - Helper `getParams<...>()` for checked extraction from the variant.
- Dependencies: only standard type traits/variant and LLVM data type support.
- Integration role: shared payload type used by `CounterMappingRegion` for MC/DC decision and branch regions.
- Risks: the API relies on assertions rather than recoverable errors when extracting the wrong variant alternative.
- Study notes: this is purely a schema/header layer; the actual MC/DC algorithms live in `CoverageMapping.h`.

## `sources/llvm-project/llvm/include/llvm/ProfileData/CtxInstrContextNode.h`

- Purpose: defines the in-memory layout for contextual profiling trees shared exactly between LLVM and compiler-rt runtime code.
- Important symbols/config:
  - `ctx_profile::ContextNode`: fixed header (`Guid`, `Next`, `NumCounters`, `NumCallsites`) plus inline trailing arrays for counters and subcontext pointers.
  - Layout helpers: `getAllocSize`, `counters()`, `subContexts()`, `entrycount()`, `size()`.
  - Macro `CTXPROF_FUNCTION_DATA(...)`: schema macro for contextual profiling runtime function-data fields.
  - `ProfileWriter`: abstract sink for contextual and flat profile sections.
- Dependencies: only C integer/stdlib headers; intentionally minimal because layout must match runtime.
- Integration role: LLVM instrumentation/runtime code uses this exact physical layout to increment counters, link subcontexts, and export contextual profile trees.
- Risks:
  - Header explicitly requires exact duplication with `compiler-rt/lib/ctx_profile/CtxInstrContextNode.h`; any divergence is an ABI break between producer and consumer.
  - Inline trailing-array layout means alignment/size changes are dangerous and tightly coupled to lowering code.
- Study notes: this file is primarily an ABI contract, not an algorithmic component.

## `sources/llvm-project/llvm/include/llvm/ProfileData/DataAccessProf.h`

- Purpose: declares storage and serialization APIs for data-access profiling records used by static data partitioning and related profile-guided analysis.
- Important symbols/config:
  - Public record types: `SourceLocation`, `DataAccessProfRecord`, `SymbolHandle`/`SymbolHandleRef`.
  - Internal compact refs: `internal::SourceLocationRef`, `internal::DataAccessProfRecordRef`.
  - `DataAccessProfData`: owns records, canonicalized strings, known-cold symbol sets, and serialization/deserialization helpers.
  - Mutators: `setDataAccessProfile(...)`, `addKnownSymbolWithoutSamples(...)`.
  - Queries: `getProfileRecord`, `isKnownColdSymbol`, array-ref getters for internal collections.
- Dependencies: uses `InstrProf.h`, LLVM allocators/string saver, `MapVector`, `SetVector`, and variant-based symbol IDs.
- Integration role: packages sampled/static data-access facts into a reusable profile container that can be embedded alongside other profiling formats.
- Risks:
  - Symbol identity is a variant of stable symbol name or string-literal content hash; callers must canonicalize consistently before lookup.
  - Duplicate records are treated as errors; aggregation must happen before insertion.
- Study notes: note the split between owned external-facing data (`std::string`) and arena-backed internal refs (`StringRef`) for compact storage.

## `sources/llvm-project/llvm/include/llvm/ProfileData/ETMTraceDecoder.h`

- Purpose: declares an abstract decoder interface for ETM trace streams that turns raw trace bytes into instruction ranges.
- Important symbols/config:
  - `ETMDecoder::create(...)` factory keyed by `object::Binary`, `Triple`, and optional `TraceID`.
  - Nested callback interface `Callback::processInstructionRange(uint64_t Start, uint64_t End)`.
  - `processTrace(ArrayRef<uint8_t>, Callback&)`.
- Dependencies: relies on target triple, object binary abstraction, `Expected`, and `Error`.
- Integration role: provides a pluggable trace-decoding surface for profile or execution-trace consumers without exposing decoder implementation details in the header.
- Risks: interface is intentionally minimal; correctness depends entirely on backend-specific implementations not shown here, especially target/trace-ID matching.
- Study notes: this file is a pure abstraction boundary.

## `sources/llvm-project/llvm/include/llvm/ProfileData/FunctionId.h`

- Purpose: defines a compact sample-profile function identifier that can represent either a string name or a precomputed 64-bit MD5 hash.
- Important symbols/config:
  - `sampleprof::FunctionId` with dual representation: `Data != nullptr` means string, otherwise `LengthOrHashCode` is hash.
  - Core operations: `equals`, `compare`, `str`, `stringRef`, `getHashCode`, `isStringRef`, `empty`.
  - LLVM/STL map support: `DenseMapInfo<FunctionId>` and `std::hash<FunctionId>`.
- Dependencies: uses `MD5`, `StringRef`, hashing helpers, raw streams.
- Integration role: avoids forced string materialization when reading binary/extbinary sample profiles that already store hashed function identities.
- Risks:
  - A hash-form `FunctionId` is intentionally never equal to a string-form `FunctionId` even if the hash corresponds to that string.
  - `stringRef()` asserts if called on a hash-form object.
  - Empty/tombstone sentinel handling matters because `DenseMapInfo` reserves special hash values.
- Study notes: compare semantics are total-ordering-friendly but not identity-recovering; treat this as an opaque key type, not a universal name wrapper.

## `sources/llvm-project/llvm/include/llvm/ProfileData/GCOV.h`

- Purpose: declares LLVM’s reader/model/printer for GCC-style `gcov` coverage files (`.gcno` and `.gcda`).
- Important symbols/config:
  - `GCOV::Options`: rendering/output policy bundle.
  - `GCOVBuffer`: endian-aware buffer reader with format/version probing and string/int helpers.
  - Coverage model: `GCOVFile`, `GCOVFunction`, `GCOVBlock`, `GCOVArc`, `GCOVBlockLocation`.
  - Top-level helper: `gcovOneInput(...)`.
- Dependencies: uses `MemoryBuffer`, `DataExtractor`, various ADT containers, demangling via deferred `GCOVFunction::getName(bool)`, and raw stream output.
- Integration role: parses gcov artifacts into CFG/function/block structures, computes counts/cycles, and prints gcov-compatible reports.
- Risks:
  - File-format handling is version-branchy (`V304`..`V1200`) and endian-sensitive.
  - Parsing APIs print directly to `errs()` on malformed input, so they mix library logic with diagnostic side effects.
  - Graph count propagation and cycle handling are algorithmically delicate; incorrect tree/cycle accounting would skew coverage totals.
- Study notes: `GCOVBuffer` is the low-level parser; `GCOVFunction`/`GCOVBlock` are the useful semantic layers for understanding report generation.

## `sources/llvm-project/llvm/include/llvm/ProfileData/HashKeyMap.h`

- Purpose: generic wrapper that replaces an associative container’s original key with `hash_value(KeyT)` to save memory and speed lookups.
- Important symbols/config:
  - Template `HashKeyMap<MapT, KeyT, ValueT, ...>` deriving from `MapT<hashed-key, ValueT, ...>`.
  - Key APIs: `try_emplace`, `operator[]`, `find`, `lookup`, `count`, `erase`.
  - Requires `llvm::hash_value(KeyT)` support.
- Dependencies: only hashing utilities and the chosen underlying map template.
- Integration role: used where hash-collision risk is acceptable and preserving the original key is unnecessary or moved into the mapped value.
- Risks:
  - Hash collisions are silently treated as key equivalence; this is explicitly not safe for correctness-critical data structures.
  - The original key is not stored unless the mapped type does so itself.
- Study notes: header comment gives the intended use case clearly: profile-loading/performance-sensitive scenarios where occasional collision is tolerable.

## `sources/llvm-project/llvm/include/llvm/ProfileData/IndexedMemProfData.h`

- Purpose: defines the compact indexed in-memory representation for MemProf data and declares the writer entry point for emitting it.
- Important symbols/config:
  - `memprof::IndexedMemProfData`: maps of `Records`, `Frames`, and `CallStacks`.
  - Dedup helpers: `addFrame`, `addCallStack`.
  - Stable-ish IDs: `hashFrame` and `hashCallStack` use truncated 8-byte BLAKE3 via `HashBuilder`.
  - Writer API: `writeMemProf(...)`, which can also emit `DataAccessProfData` and `MemProfSummary`.
- Dependencies: uses `InstrProf.h`, `MemProf.h`, `DataAccessProf.h`, BLAKE3, and LLVM hash utilities.
- Integration role: canonicalizes/deduplicates MemProf components before serialization into indexed profile output.
- Risks:
  - IDs are hash-derived and persisted in some format versions; collision probability is low but non-zero.
  - The header notes version-specific persistence semantics up to MemProf Version 2, so format consumers must treat IDs as lookup keys, not semantic payload.
- Study notes: focus on the dedup/indexing design: records reference call stacks, call stacks reference frames, and hashes are the canonical IDs.

## `sources/llvm-project/llvm/include/llvm/ProfileData/InstrProf.h`

- Purpose: the main instrumentation-profile umbrella header defining naming conventions, file formats, error types, symbol-table machinery, records, and utilities for PGO/coverage/value profiling.
- Important symbols/config:
  - Stream/patching: `ProfOStream`, `PatchItem`.
  - Naming/section helpers: `getInstrProfSectionName`, many `getInstrProf*VarPrefix/Name` functions, coverage-variable names, runtime hook names.
  - PGO naming/canonicalization: `getPGOFuncName`, `getIRPGOFuncName`, `getPGOFuncNameVarName`, metadata helpers.
  - Error model: `instrprof_error`, `InstrProfError`.
  - Symbol table: `InstrProfSymtab` for MD5/name/address/vtable resolution.
  - Records: `InstrProfValueSiteRecord`, `InstrProfRecord`, `NamedInstrProfRecord`.
  - Format namespaces: `IndexedInstrProf` and `RawInstrProf`, each with versioning, magic, and layout structs (`Header`, `Summary`, `ProfileData`, `VTableProfileData`).
  - Profiling kind flags: `InstrProfKind`.
- Dependencies: this header spans IR, profile summary, triples/host, endian streams, MD5, command-line flags, and large generated schemas from `InstrProfData.inc`.
- Integration role: central contract between instrumented code generation, compiler-rt runtime emission, profile readers/writers, PGO optimization passes, and coverage subsystems.
- Risks:
  - Many APIs are format-version sensitive; both indexed and raw formats evolve independently.
  - Name handling mixes raw names, IRPGO names, canonical names, MD5 hashes, and address mappings; incorrect choice leads to missed profile matches.
  - `InstrProfSymtab` uses sorted mutable vectors finalized lazily; callers depend on that hidden invariant.
  - `InstrProfRecord` merges/scales both counter and value-profile data, so partial updates can desynchronize counts and value sites if misused.
- Study notes:
  - `InstrProfData.inc` is the schema source for multiple on-disk/in-memory structs.
  - Conceptually split the file into four layers: naming/runtime hooks, symbol/name resolution, logical profile records, and raw/indexed binary format definitions.
