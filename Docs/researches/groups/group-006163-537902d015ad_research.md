## `sources/llvm-project/llvm/include/llvm/Analysis/TargetTransformInfo.h`
- **Purpose:** Declares LLVM’s main IR-to-target query interface. Mid-end passes use `TargetTransformInfo` (`TTI`) to ask about costs, legality, vectorization, unrolling, address spaces, intrinsics, inlining, hardware loops, reductions, and ABI-sensitive lowering behavior.
- **Important symbols/configuration:** `MemIntrinsicInfo`, `HardwareLoopInfo`, `MemIntrinsicCostAttributes`, `IntrinsicCostAttributes`, `TailFoldingStyle`, `TailFoldingInfo`, `TargetCostKind`, `TargetCostConstants`, `PointersChainInfo`, `UnrollingPreferences`, `PeelingPreferences`, `MemCmpExpansionOptions`, `VectorInstrContext`, `CastContextHint`, `ShuffleKind`, `OperandValueInfo`, `RegisterKind`, `CacheLevel`, `MemIndexedMode`, `VPLegalization`. `TargetIRAnalysis` is the new-PM analysis wrapper; `TargetTransformInfoWrapperPass` is the legacy immutable pass wrapper.
- **Dependencies:** Pulls in IR classes, loop/vectorization analysis types, `InstructionCost`, `KnownBits`, branch probability, atomic ordering, pass-manager support, and target library hooks.
- **Integration role:** This header is the contract that target backends satisfy and optimization passes consume. It centralizes policy for inlining, loop transforms, memory op legality, address-space reasoning, scalable/fixed vector strategy, and VP legalization.
- **Risks:** Extremely wide interface surface; targets can diverge substantially from defaults, so callers must not assume generic behavior. Many queries are target- and context-sensitive, and misuse can cause wrong profitability decisions rather than immediate correctness failures. Legacy and new pass-manager entry points both exist, so analysis plumbing matters.
- **Study notes:** Read this as the canonical list of “what the optimizer may ask the backend.” The enums and helper attribute structs are the stable vocabulary; most real behavior lives in target-specific implementations or the impl base in the companion header.

## `sources/llvm-project/llvm/include/llvm/Analysis/TargetTransformInfoImpl.h`
- **Purpose:** Supplies the default implementation layer for the `TTI` contract: a virtual base (`TargetTransformInfoImplBase`) plus CRTP helper (`TargetTransformInfoImplCRTPBase<T>`) that implements common logic and conservative fallbacks.
- **Important symbols/configuration:** `TargetTransformInfoImplBase` stores `const DataLayout &DL` and defines defaults for nearly every TTI hook. The CRTP layer implements generic `getGEPCost`, `getPointersChainCost`, `getInstructionCost`, speculative-execution cost, and default tail-call support delegation.
- **Dependencies:** Uses `ScalarEvolutionExpressions`, `ValueTracking`, `VectorUtils`, `DataLayout`, GEP type iterators, intrinsic and operator utilities, and pattern-matching.
- **Integration role:** Backend TTI classes inherit from this to override only target-specific hooks. Generic mid-end passes therefore always have some answer, even if target code only partially specializes the interface.
- **Risks:** Defaults are heuristic and often deliberately coarse (`1`, `TCC_Basic`, `false`, `InstructionCost::getInvalid()`). If a target forgets to override critical hooks, optimization quality can degrade badly. Some methods intentionally `llvm_unreachable("Not implemented")`, notably `getInstructionCost`/`getPointersChainCost` in the base and `isUniform` for custom uniformity, so wrong inheritance path or missing override can crash. Comments note at least one likely-dead overload (`const getGEPCost` in base).
- **Study notes:** The CRTP `getInstructionCost()` switch is the most useful map from IR opcode to lower-level TTI hooks. It shows how GEPs, loads/stores, casts, shuffles, selects, compares, and intrinsics are normalized before target-specific costing. This file is where LLVM’s “generic cost model” really starts.

## `sources/llvm-project/llvm/include/llvm/Analysis/TensorSpec.h`
- **Purpose:** Defines a compact tensor schema object used by LLVM’s ML/TF-related utilities: tensor name, port, shape, element type, element count, and byte size.
- **Important symbols/configuration:** `SUPPORTED_TENSOR_TYPES(M)` macro lists supported C++ storage types and drives `TensorType` enum plus `TensorSpec::getDataType<T>()` specializations. Core APIs are `createSpec<T>()`, `getElementCount()`, `getElementByteSize()`, `getTotalTensorBufferSize()`, `toJSON()`, `tensorValueToString()`, and `getTensorSpecFromJSON()`.
- **Dependencies:** JSON forward declarations, `LLVMContext`, `StringMap`, `llvm-config.h`, and ABI export macros.
- **Integration role:** Used as the schema layer for model inputs/outputs, training logs, and TFLite evaluation APIs. It bridges raw tensor bytes with typed metadata and JSON serialization.
- **Risks:** Type support is intentionally closed over the macro list; unsupported element types fail at specialization level. `shape` is trusted as provided here; validation logic is not visible in this header. Correctness of byte interpretation depends on host/evaluator type-size and encoding compatibility.
- **Study notes:** The macro-driven type list is the central extensibility point. Equality is structural over name/port/type/shape, not element count or byte size directly.

## `sources/llvm-project/llvm/include/llvm/Analysis/Trace.h`
- **Purpose:** Represents a hot trace as an ordered vector of `BasicBlock *`, treating it like a single-entry, multi-exit hot path for trace-based optimizations.
- **Important symbols/configuration:** `Trace` stores `BasicBlocks`; key APIs are `getEntryBasicBlock()`, `getFunction()`, `getModule()`, `getBlockIndex()`, `contains()`, `dominates()`, iterators, `erase()`, `print()`, and `dump()`.
- **Dependencies:** Only basic STL containers/asserts in the header; LLVM IR types are forward-declared.
- **Integration role:** Lightweight container for analyses or transforms that reason about hot fall-through paths rather than CFG-wide dominance.
- **Risks:** `getEntryBasicBlock()` and `dominates()` assume the trace contains queried blocks; empty traces or invalid membership trigger undefined access or assertions. Membership checks are linear scans, so repeated use on large traces is O(n).
- **Study notes:** Dominance here is trace-order dominance, not CFG dominance. The type is intentionally minimal and old-style.

## `sources/llvm-project/llvm/include/llvm/Analysis/TypeBasedAliasAnalysis.h`
- **Purpose:** Declares metadata-driven type-based alias analysis (`TBAA`) result and pass wrappers.
- **Important symbols/configuration:** `TypeBasedAAResult` inherits `AAResultBase`, stores `UsingTypeSanitizer`, and exposes `alias`, `aliasErrno`, `getModRefInfoMask`, `getMemoryEffects`, and `getModRefInfo` overloads. `shouldUseTBAA()` disables TBAA when type sanitizer is active. `TypeBasedAA` is the new-PM analysis; `TypeBasedAAWrapperPass` is the legacy immutable pass.
- **Dependencies:** AliasAnalysis framework, pass manager, legacy pass support, `MemoryLocation`, `MDNode`, `CallBase`, `Function`.
- **Integration role:** Supplies one AA provider in LLVM’s alias pipeline, using TBAA metadata to refine aliasing and mod/ref answers.
- **Risks:** Explicitly avoids using TBAA under type sanitizer because optimization could remove accesses needed for runtime checking. As metadata-based AA, precision depends on IR metadata quality; incorrect metadata can cause unsoundness in downstream optimizations.
- **Study notes:** This header exposes policy more than algorithm. The most important visible behavior is the sanitizer gate and the availability of both new/legacy PM wrappers.

## `sources/llvm-project/llvm/include/llvm/Analysis/TypeMetadataUtils.h`
- **Purpose:** Declares helper functions for devirtualization and type metadata handling, especially around `llvm.type.test`, `llvm.type.checked.load`, and vtable inspection.
- **Important symbols/configuration:** `CfiFunctionLinkage` classifies CFI jumptable linkage needs. `DevirtCallSite` pairs vcall offset with a `CallBase &`. Utility APIs: `findDevirtualizableCallsForTypeTest`, `findDevirtualizableCallsForTypeCheckedLoad`, `getPointerAtOffset`, `getFunctionAtVTableOffset`, `replaceRelativePointerUsersWithZero`.
- **Dependencies:** Small vectors, constants, dominator tree, module/global/function/call IR types.
- **Integration role:** Shared support for passes that do devirtualization, CFI-related transformations, GlobalDCE, and vtable-relative pointer handling.
- **Risks:** The offset-based APIs are ABI-sensitive and rely on exact constant-layout interpretation. The comment documents special handling for “relative pointers” in vtables; mistakes here would misidentify callees or corrupt devirtualization assumptions.
- **Study notes:** `getPointerAtOffset()` is the conceptual centerpiece: it recursively peels aggregates/expressions and recognizes relative-vtable pointer encodings. This is analysis infrastructure, not a pass itself.

## `sources/llvm-project/llvm/include/llvm/Analysis/UniformityAnalysis.h`
- **Purpose:** Binds LLVM IR (`SSAContext`) to the generic uniformity framework and exposes analysis/printer/legacy-pass wrappers.
- **Important symbols/configuration:** `extern template class GenericUniformityInfo<SSAContext>;`, `using UniformityInfo = GenericUniformityInfo<SSAContext>;`, `UniformityInfoAnalysis`, `UniformityInfoPrinterPass`, `UniformityInfoWrapperPass`.
- **Dependencies:** Generic uniformity infrastructure, `SSAContext`, pass manager, legacy `FunctionPass`.
- **Integration role:** Computes per-function uniformity information for GPU/SIMT-sensitive analyses and potentially for target hooks such as `TTI::getValueUniformity()` or divergence-related decisions.
- **Risks:** The header notes TODOs for verification only; no visible validation safeguards. Legacy wrapper stores `Function *Fn` and `UniformityInfo UI`, so lifecycle/reset correctness matters in implementation.
- **Study notes:** This file is a thin adaptation layer. The substantive analysis algorithm lives in the generic template, not here.

## `sources/llvm-project/llvm/include/llvm/Analysis/Utils/ImportedFunctionsInliningStatistics.h`
- **Purpose:** Tracks ThinLTO/import-related inlining statistics, especially distinguishing raw imported-function inlines from inlines that ultimately reach the importing module.
- **Important symbols/configuration:** `ImportedFunctionsInliningStatistics` with inner `InlineGraphNode` storing `InlinedCallees`, `NumberOfInlines`, `NumberOfRealInlines`, `Imported`, `Visited`. Public APIs: `setModuleInfo`, `recordInline`, `dump`. Sorting uses `SortedNodesTy` over `StringMap` entries. `InlinerFunctionImportStatsOpts` selects `No`, `Basic`, or `Verbose`.
- **Dependencies:** `SmallVector`, `StringMap`, `StringRef`, `Module`, `Function`, STL containers, smart pointers.
- **Integration role:** Observability/diagnostics utility for the inliner and ThinLTO workflows, not an optimization itself.
- **Risks:** Graph correctness depends on all relevant inlines being recorded. The design uses stable heap-allocated nodes because callees are stored as raw pointers in adjacency lists; that stability requirement is explicitly called out. Statistics are directional and depend on DFS marking from non-imported callers.
- **Study notes:** “Real inlines” means reachability into non-imported code after chains of bottom-up inlining, which is a more meaningful ThinLTO outcome metric than raw direct inline count.

## `sources/llvm-project/llvm/include/llvm/Analysis/Utils/Local.h`
- **Purpose:** Declares a local IR utility to materialize the offset portion of a GEP-like expression.
- **Important symbols/configuration:** `emitGEPOffset(IRBuilderBase *Builder, const DataLayout &DL, User *GEP, bool NoAssumptions = false)`.
- **Dependencies:** `IRBuilderBase`, `DataLayout`, `User`, `Value`.
- **Integration role:** Reusable helper for passes that need an integer byte offset from a `getelementptr` instruction or constant expression without reimplementing GEP offset arithmetic.
- **Risks:** Correctness depends on `User *GEP` actually being a GEP form supported by the implementation. `NoAssumptions` affects overflow assumptions during index computation, so callers must choose conservatively when preserving semantics matters.
- **Study notes:** Very small API surface; the interesting part is semantic intent: compute offset only, not base+offset.

## `sources/llvm-project/llvm/include/llvm/Analysis/Utils/TFUtils.h`
- **Purpose:** Declares TFLite/SavedModel evaluation utilities for LLVM ML integrations, gated behind `LLVM_HAVE_TFLITE`.
- **Important symbols/configuration:** Entire file is conditional on `#ifdef LLVM_HAVE_TFLITE`. `TFModelEvaluator` owns an opaque `TFModelEvaluatorImpl`. Nested `EvaluationResult` owns an opaque `EvaluationResultImpl` and exposes typed/untyped tensor access. Main APIs: constructor from model path and input/output `TensorSpec`s, `evaluate()`, `getInput()`, `getUntypedInput()`, `isValid()`.
- **Dependencies:** `TensorSpec`, `LLVMContext`, JSON support, `StringMap`, vectors, smart pointers, `llvm-config.h`.
- **Integration role:** Runtime bridge for executing ML models from LLVM code, likely for advisor-driven optimization workflows or tests.
- **Risks:** Disabled entirely when TFLite support is not compiled in. `evaluate()` can invalidate the evaluator on failure. Tensor storage is raw/untyped underneath, so shape/type mismatches are caller hazards. Move construction/assignment are selectively disabled on the evaluator itself.
- **Study notes:** The API is intentionally opaque and lifecycle-oriented: initialize inputs, mutate raw buffers, call `evaluate`, consume result buffers before `EvaluationResult` destruction.

## `sources/llvm-project/llvm/include/llvm/Analysis/Utils/TrainingLogger.h`
- **Purpose:** Implements a streaming binary-ish logger for MLGO-style feature/reward datasets with JSON framing and raw tensor payloads.
- **Important symbols/configuration:** `Logger` owns `raw_ostream`, `FeatureSpecs`, `RewardSpec`, `IncludeReward`, `ObservationIDs`, and `CurrentContext`. Core APIs: constructor, `switchContext`, `startObservation`, `endObservation`, `flush`, `logReward<T>()`, `logTensorValue()`. Private helpers `writeHeader`, `writeTensor`, `logRewardImpl`.
- **Dependencies:** `TensorSpec`, JSON support, `LLVMContext`, `StringMap`, smart pointers, optional/vector, compile-time config.
- **Integration role:** Logging backend for training data collection from optimization passes. It serializes a schema header plus per-context/per-observation raw feature tensors and optional rewards.
- **Risks:** Protocol is stateful and positional: callers must log each feature exactly once per observation in spec order. The format mixes text JSON records with raw bytes, so consumers must use tensor sizes from the header rather than newline parsing. `IncludeReward` changes legal API usage.
- **Study notes:** The comments define the wire format in detail; that is effectively the ABI of this utility. `ObservationIDs` track per-context observation numbering.

## `sources/llvm-project/llvm/include/llvm/Analysis/ValueLattice.h`
- **Purpose:** Defines `ValueLatticeElement`, LLVM’s lattice carrier for sparse/value-flow analyses over constants, undef, ranges, and overdefined states.
- **Important symbols/configuration:** States are `unknown`, `undef`, `constant`, `notconstant`, `constantrange`, `constantrange_including_undef`, `overdefined`. `MergeOptions` controls undef inclusion and widening thresholds. Key APIs: constructors/factories (`get`, `getNot`, `getRange`, `getOverdefined`), predicates, `mark*` mutators, `mergeIn`, `intersect`, `getCompare`, `asConstantInteger`, `asConstantRange`, stream printer. The storage is a tagged union of `Constant *` or `ConstantRange`; `NumRangeExtensions` tracks widening.
- **Dependencies:** `ConstantRange`, `Constants`, compiler support macros, `DataLayout`, compare predicates.
- **Integration role:** Fundamental data type for value-tracking analyses such as lazy value info and interprocedural propagation where exact constants may degrade into ranges or overdefined.
- **Risks:** Manual union lifetime management is delicate but explicit via `destroy()`, copy/move constructors, and state transitions. Widening can intentionally collapse precision to `overdefined` after repeated range growth. `undef` is treated specially and can merge into constants/ranges, which callers must interpret carefully.
- **Study notes:** Distinguish `mergeIn` from `intersect`: `mergeIn` is CFG/path join, `intersect` is combining independent facts at one point. Integer constants prefer range representation in some paths, especially for vector integers.

## `sources/llvm-project/llvm/include/llvm/Analysis/ValueLatticeUtils.h`
- **Purpose:** Declares eligibility checks for interprocedural value tracking across functions and globals.
- **Important symbols/configuration:** `canTrackArgumentsInterprocedurally(Function *F)`, `canTrackReturnsInterprocedurally(Function *F)`, `canTrackGlobalVariableInterprocedurally(GlobalVariable *GV)`.
- **Dependencies:** Only forward declarations for `Function` and `GlobalVariable`.
- **Integration role:** Shared policy helpers for data-flow analyses that want to propagate lattice facts across call boundaries or through globals.
- **Risks:** The criteria are intentionally restrictive: local linkage, no address-taken arguments/functions, exact definitions, non-`naked` returns, and globals used only by non-volatile loads/stores. Analyses depending on these helpers will simply refuse interprocedural tracking outside those cases.
- **Study notes:** This file is pure policy declaration; implementation details and exact scans are elsewhere. The comments describe the intended safety envelope clearly.
