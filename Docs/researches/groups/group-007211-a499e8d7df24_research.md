## `sources/llvm-project/llvm/tools/llvm-profdata/llvm-profdata.cpp`
Purpose: monolithic CLI entrypoint for `llvm-profdata`, implementing `show`, `merge`, `overlap`, and `order` subcommands over instrumentation, sample, and MemProf profile formats.

Important symbols/configuration:
- Global `cl::SubCommand` and many `cl::opt` declarations define nearly all CLI behavior, including profile kind/format selection, remapping, correlation, concurrency, filtering, and output formatting.
- Error/reporting helpers: `warn`, `exitWithError`, `handleMergeWriterError`.
- Merge pipeline: `WeightedFile`, `WriterContext`, `loadInput`, `mergeWriterContexts`, `mergeInstrProfile`, `mergeSampleProfile`, `supplementInstrProfile`.
- Filtering/remapping: `SymbolRemapper`, `filterFunctions`.
- Overlap analysis: `overlapInstrProfile`, `SampleOverlapAggregator`, `MatchStep`, `SampleOverlapStats`.
- Show pipeline: `showInstrProfile`, `showSampleProfile`, `showMemProfProfile`, `showDebugInfoCorrelation`.
- Ordering pipeline: `order_main` builds a temporal-profile-based function order using `BalancedPartitioning`.

Dependencies:
- Heavy use of LLVM profile libraries: `InstrProfReader/Writer`, `SampleProfileReader/Writer`, MemProf readers/builders, `InstrProfCorrelator`, `ProfileSummaryBuilder`.
- Uses `vfs::getRealFileSystem`, `ThreadPool`, `HTTPClient`/`DebuginfodFetcher`, `Regex`, `MD5`, `yaml::Output`, and object build-id helpers.
- Depends on sample profile layout enums and discriminator controls from `SampleProf`/`Support/Discriminator`.

Integration role:
- This is the top-level tool binary for profile inspection/transformation. It bridges on-disk profile formats, symbol/debug correlation, summary generation, and output serialization.
- It also contains format-conversion and hybrid workflows, e.g. supplementing instrumentation profiles with sample profiles, or converting sample profile layout.

Risks:
- Very large single translation unit; behavior is spread across globals and long functions, making option interaction fragile.
- Merge behavior is sensitive to profile-kind mismatches, correlation mode exclusivity, and deferred error handling semantics.
- Parallel merge shares global options and merges per-thread `WriterContext`s; correctness relies on careful locking and `InstrProfWriter` merge semantics.
- Regex-based function filtering mutates global filter strings for MSVC escaping, which is surprising stateful behavior.
- Some code paths intentionally warn instead of fail, depending on `FailureMode`; callers must understand partial-success outputs.

Study notes:
- Read by subcommand: merge, overlap, show, order.
- The most reusable internal abstractions are `WriterContext`, `SampleOverlapAggregator`, and `SymbolRemapper`.
- Pay attention to how profile summaries drive thresholds in overlap/hotness/supplement flows.
- Temporal profile support appears in both merge/show/order paths.

## `sources/llvm-project/llvm/tools/llvm-profgen/CMakeLists.txt`
Purpose: build definition for the `llvm-profgen` tool.

Important symbols/configuration:
- `LLVM_LINK_COMPONENTS` pulls in target descriptors/disassemblers, DWARF/PDB debug info, MC/Object/Core/IPO/ProfileData/Support/Symbolize/TargetParser.
- `add_llvm_tool(llvm-profgen ...)` compiles `llvm-profgen.cpp`, `PerfReader.cpp`, `CSPreInliner.cpp`, `ProfiledBinary.cpp`, `ProfileGenerator.cpp`, `MissingFrameInferrer.cpp`.

Dependencies:
- Build explicitly depends on IPO and ProfileData, which matches use of sample-profile and profiled-call-graph logic.
- Symbolization and binary decoding dependencies indicate this tool works directly from binaries and debug info.

Integration role:
- Declares the profgen executable’s implementation boundary and the LLVM libraries required to link perf-trace decoding, symbolization, and profile generation.

Risks:
- `AllTargets*` linkage is broad and may increase link time/binary size, but supports cross-target disassembly/symbolization needs.

Study notes:
- This file is the quickest map of the tool’s major source files and its dependence on binary/debug/profile infrastructure.

## `sources/llvm-project/llvm/tools/llvm-profgen/CSPreInliner.cpp`
Purpose: implements a context-sensitive sample-profile “pre-inliner” that predicts global inlining decisions and mutates context profiles accordingly before final profile emission.

Important symbols/configuration:
- CLI knobs: `EnableCSPreInliner`, `UseContextCostForPreInliner`, `SamplePreInlineReplay`, `CSPreinlMultiplierForPrevInl`.
- Stats: `PreInlNumCSInlined`, `PreInlNumCSNotInlined`, and limit-hit counters.
- Core methods:
  - `buildTopDownOrder()` builds a hotness-pruned profiled call graph and processes SCCs in reverse order.
  - `getInlineCandidates()` walks child contexts in the `SampleContextTracker` trie, using callsite counts or callee head samples.
  - `shouldInline()` computes a threshold from summary cold/hot cutoffs and optionally biases toward prior compiler inline decisions.
  - `processFunction()` performs bounded greedy inlining via `ProfiledCandidateQueue`.
  - `run()` applies the full pass and prunes non-inlined context profiles.

Dependencies:
- Uses `ProfiledBinary` for size estimation, `SampleContextTracker` and `ContextTrieNode` for context-tree traversal, `ProfileSummaryBuilder` for hot/cold thresholds, `ProfiledCallGraph` plus SCC iteration for ordering.

Integration role:
- Sits between raw context-profile collection and final sample-profile output. Its goal is to reduce context-profile size and better approximate cross-module/ThinLTO inline effects.

Risks:
- Heuristics are machine-code-size based, not LLVM IR size based; the file notes this mismatch explicitly.
- Thresholding depends on summary percentiles and global flags, so changes elsewhere can shift profile shape materially.
- `buildStaticFuncMap`/GUID remapping is not here; this pass assumes context names already line up.
- Replay mode fully trusts prior inlining marks, which can preserve existing bias rather than recomputing.

Study notes:
- The key state mutation is `markContextSamplesInlined` plus `ContextShouldBeInlined`/`InlinedContext` attributes.
- The pass is greedy, priority-queue driven, and size-budget constrained, not a full inliner cost model.

## `sources/llvm-project/llvm/tools/llvm-profgen/CSPreInliner.h`
Purpose: declares the pre-inliner data structures and API.

Important symbols/configuration:
- `ProfiledInlineCandidate`: `(FunctionSamples*, CallsiteCount, SizeCost)`.
- `ProfiledCandidateComparer`: priority ordering favors zero-size callees, then hotter callsites, then smaller size, then GUID for determinism.
- `ProfiledCandidateQueue`: `PriorityQueue` specialization.
- `CSPreInliner`: constructor plus `run()`, with helpers for candidate discovery, ordering, size estimation, and decision-making.

Dependencies:
- Includes `ProfiledBinary.h`, `ProfileCommon.h`, `SampleProf.h`, `ProfiledCallGraph.h`, `SampleContextTracker.h`.

Integration role:
- Defines the contract consumed by `llvm-profgen` profile generation code when CSSPGO pre-inlining is enabled.

Risks:
- Comments indicate correctness and quality depend on consistency between call-target counts and context entry counts.
- Header exposes mutable heuristic-driven behavior but not the option definitions; those come from the `.cpp` and external sample-profile loader globals.

Study notes:
- The comparator is the clearest statement of prioritization policy.
- `UseContextCost`, `ContextTracker`, `Binary`, and `Summary` are the pass’s entire working state.

## `sources/llvm-project/llvm/tools/llvm-profgen/CallContext.h`
Purpose: lightweight helpers for formatting sample-profile call contexts as strings.

Important symbols/configuration:
- `getCallSite(const SampleContextFrame&)` formats `func:line[.discriminator]`.
- `getLocWithContext(const SampleContextFrameVector&)` joins frames with ` @ ` in caller-to-callee order.
- `getReversedLocWithContext(...)` joins in reverse order.

Dependencies:
- Uses `SampleProf` context/frame types and LLVM `reverse`.

Integration role:
- Shared presentation utility for diagnostics or emitted textual context descriptions.

Risks:
- `getLocWithContext` repeatedly calls `OContextStr.str().size()` inside the loop, which is simple but potentially inefficient.
- Formatting is purely string-based and not canonicalized beyond the visible fields.

Study notes:
- This file is formatting-only; no parsing or structural logic lives here.

## `sources/llvm-project/llvm/tools/llvm-profgen/ErrorHandling.h`
Purpose: shared fatal-error/warning helpers for `llvm-profgen`.

Important symbols/configuration:
- `exitWithError` overloads for `Twine`, `std::error_code`, and `Error`.
- `unwrapOrError(Expected<T>)` for fail-fast extraction.
- `emitWarningSummary` prints a percentage/count summary line.

Dependencies:
- Uses LLVM `WithColor`, `Error`, `Errc`, and `Twine`.

Integration role:
- Centralizes tool-branded error printing (`llvm-profgen`) and consistent fatal-exit behavior across readers/generators.

Risks:
- `exitWithError(Error E, StringRef Whence)` converts through `errorToErrorCode`, which may flatten richer structured errors.
- Helpers are inline and fatal; callers cannot recover.

Study notes:
- `emitWarningSummary` is used heavily in perf parsing/unwinding quality reporting.

## `sources/llvm-project/llvm/tools/llvm-profgen/MissingFrameInferrer.cpp`
Purpose: infers omitted stack frames by searching for unique tail-call paths between observed frames.

Important symbols/configuration:
- CLI option: `MaximumSearchDepth`.
- Stats track unique/multiple/unreachable tail-call path cases and tail-call graph structure.
- `initialize()` refines static call/tail-call edges using sampled branch data, then materializes function-level edge maps.
- `computeUniqueTailCallPath(...)` has two overloads:
  - address-to-function entry via tail-call instruction map,
  - function-to-function DFS with caching.
- `inferMissingFrames(uint64_t From, uint64_t To, ...)` attempts direct-call or unique-tail-path recovery.
- `inferMissingFrames(const Context&, NewContext&)` applies pairwise inference across a whole context stack.

Dependencies:
- Uses `ProfiledBinary` for address→function mapping, `PerfReader` sample counters for dynamic branch evidence, LLVM stats/debug helpers, and `DenseSet`/`SmallVector`.

Integration role:
- Improves reconstructed call contexts before profile generation, especially for tail-call-heavy code where frame-pointer or unwinder output omits frames.

Risks:
- Only unique paths are accepted; multi-path reachability is treated as unusable, favoring precision over coverage.
- Search is bounded by `MaximumSearchDepth`; deep valid chains can be missed.
- Correctness depends on tail-call edge quality from static analysis plus optional dynamic refinement.
- Cached reachability is path-sensitive enough to require cycle/visiting handling; subtle graph changes can alter results.

Study notes:
- The core design is “recover only if confidence is high.”
- `initialize()` replacing static edges with dynamic sampled ones is important: inference quality follows perf coverage.

## `sources/llvm-project/llvm/tools/llvm-profgen/MissingFrameInferrer.h`
Purpose: declares the tail-call-based missing-frame inference engine.

Important symbols/configuration:
- Public API: constructor, `initialize`, `inferMissingFrames(Context, NewContext)`.
- Internal graph state:
  - `CallEdges`, `TailCallEdges` at instruction-address level.
  - `CallEdgesF`, `TailCallEdgesF`, `FuncToTailCallMap`, `TailCallTargetFuncs` at function level.
  - caches: `UniquePaths`, `NonUniquePaths`.
- `CallerCalleePair` + `PairHash` key cached path lookups.

Dependencies:
- Includes `PerfReader.h` for `ContextSampleCounterMap`, LLVM containers/stats.

Integration role:
- Encapsulates a graph-search subsystem used by profgen when reconstructing more complete call contexts.

Risks:
- Uses raw `BinaryFunction *` keys in hash maps/sets; lifetime stability must be guaranteed externally.
- Header comments note some naming/typo issues, but semantics are still clear.

Study notes:
- This header is useful for understanding the exact cached state and the distinction between address-level and function-level edge maps.

## `sources/llvm-project/llvm/tools/llvm-profgen/Options.h`
Purpose: declares cross-file command-line option globals for `llvm-profgen`.

Important symbols/configuration:
- Externs: `ProfGenCategory`, `OutputFilename`, `ShowDisassemblyOnly`, `ShowSourceLocations`, `SkipSymbolization`, `ShowDetailedWarning`, `InferMissingFrames`, `EnableCSPreInliner`, `UseContextCostForPreInliner`, `LoadFunctionFromSymbol`, `TimeProfGen`.

Dependencies:
- LLVM `CommandLine`.

Integration role:
- Shared declaration point so multiple source files can reference the same `cl::opt` instances defined elsewhere.

Risks:
- Global option state is pervasive and hidden; behavior can change from distant definitions.

Study notes:
- This header is the index of top-level profgen toggles that affect parsing, symbolization, inference, and timing.

## `sources/llvm-project/llvm/tools/llvm-profgen/PerfReader.cpp`
Purpose: implements perf-trace ingestion, mmap-based load-address tracking, hybrid stack+LBR unwinding, unsymbolized profile I/O, and ETM trace decoding for `llvm-profgen`.

Important symbols/configuration:
- CLI options: `SkipSymbolization`, `ShowMmapEvents`, `UseOffset`, `UseLoadableSegmentAsBase`, `IgnoreStackSamples`, `ShowDetailedWarning`, `CSProfMaxUnsymbolizedCtxDepth`, `TimeProfGen`.
- `VirtualUnwinder` methods implement the core CSSPGO reconstruction:
  - `unwindCall`, `unwindLinear`, `unwindReturn`, `unwindBranch`
  - `collectSamplesFromFrameTrie`
  - `recordBranchCount`
  - `unwind`
- Reader factory and parsing:
  - `PerfReaderBase::create`
  - `PerfScriptReader::convertPerfDataToTrace`
  - `checkPerfScriptType`, `extractLBRStack`, `extractCallstack`, `extractMMapEventForBinary`
  - `HybridPerfReader::parseSample`, `LBRPerfReader::parseSample`
  - `UnsymbolizedProfileReader::{readSampleCounters,readUnsymbolizedProfile}`
  - `ETMReader::parseETMTraces`
- Validation/reporting helpers:
  - `warnTruncatedStack`, `warnInvalidRange`, `warnIfBranchTargetMismatch`
  - `parseDataAccessPerfTraces` for vtable/type-profile-like data accesses.

Dependencies:
- Consumes `ProfiledBinary`, `ProfileGenerator`, `Options`, `ErrorHandling`, `ETMTraceDecoder`, symbolization support, timers, process execution, filesystem/temp-file helpers, regex, and perf external tool invocation.

Integration role:
- This is the ingestion boundary between raw runtime traces (`perf.data`, perf script, unsymbolized intermediate text, ETM bitstreams) and profgen’s internal `ContextSampleCounterMap`.
- It also emits the unsymbolized intermediate form used when symbolization is skipped or deferred.

Risks:
- Parsing relies on perf-script textual formats and regexes; format drift or malformed traces can break ingestion.
- Address canonicalization and mmap handling are critical; wrong base selection corrupts all downstream profiling.
- Hybrid unwinding contains many heuristics for prolog/epilog, external frames, invalid ranges, and inline-context splitting.
- `convertPerfDataToTrace` shells out to `perf`; environment/tool availability is required.
- Unsymbolized profiles depend on `UseOffset`/base-address conventions matching between writer and reader.

Study notes:
- The most important conceptual split is:
  - LBR-only => range/branch aggregation without context.
  - hybrid stack+LBR => `VirtualUnwinder` reconstructs context-sensitive counts.
- Warnings emitted here are quality signals for eventual profile trustworthiness.
- ETM support is separate and context-insensitive in this file.

## `sources/llvm-project/llvm/tools/llvm-profgen/PerfReader.h`
Purpose: declares perf/ETM readers, trace/intermediate data structures, context keys, sample counters, and the virtual unwinding state machine.

Important symbols/configuration:
- Input/model enums and structs: `InputFormat`, `PerfContent`, `InputFile`, `LBREntry`, `PerfSample`.
- Generic hashed wrapper: `Hashable<T>` used for `PerfSample` and `ContextKey`.
- Range/branch/data-access counters: `SampleCounter`, `ContextSampleCounterMap`.
- Context identifiers:
  - `ContextKey` base with LLVM-style RTTI.
  - `StringBasedCtxKey` for symbolized contexts.
  - `AddrBasedCtxKey` for unsymbolized/pseudo-probe contexts.
- `UnwindState` and nested `ProfiledFrame` encode the unwinder’s mutable call-stack trie and current LBR/IP position.
- Reader classes:
  - `PerfReaderBase`
  - `PerfScriptReader`
  - `LBRPerfReader`
  - `HybridPerfReader`
  - `UnsymbolizedProfileReader`
  - `ETMReader`
- Utility stacks: `FrameStack`, `AddressStack`.

Dependencies:
- Includes `ProfiledBinary.h`, command-line/error support, regex, streams/maps, LLVM casting.

Integration role:
- Defines the data model shared across perf parsing, unwinding, unsymbolized profile serialization, and later profile generation.

Risks:
- Hash/equality are hand-rolled; correctness depends on stable `getHashCode`/`isEqual` implementations.
- `PerfSample` aggregation stores whole call/LBR stacks; memory use can grow with trace diversity.
- `UnwindState` mutates a trie of `ProfiledFrame`s during replay; subtle invariants matter, especially `CurrentLeafFrame`/`InstPtr` alignment.
- Several comments acknowledge heuristic behavior around bogus ranges, external frames, and inlining.

Study notes:
- Read this header before `PerfReader.cpp`; it provides the conceptual model for all parsing and unwinding logic.
- `isValidFallThroughRange` is a small but central invariant used throughout range handling.
