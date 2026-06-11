## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ASanStackFrameLayout.h`
- Purpose: declares ASan stack-frame layout helpers used to place local allocas, compute frame metadata, and synthesize shadow bytes for stack poisoning.
- Important symbols: redzone magic constants must stay aligned with compiler-rt runtime values; `ASanStackVariableDescription` is both input/output and carries size/alignment/lifetime/alloca/line/assigned offset; `ASanStackFrameLayout` reports granularity, frame alignment, and total size.
- Dependencies/integration: depends on `AllocaInst`, `SmallVector`, `SmallString`; intended for sanitizer instrumentation passes that must coordinate compile-time layout with ASan runtime decoding (`ComputeASanStackFrameDescription`).
- Risks/study notes: header explicitly allows variable reordering/mutation by layout computation, so callers must not assume stable input order; shadow semantics differ for in-scope vs after-scope state via `GetShadowBytes` vs `GetShadowBytesAfterScope`.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/AddDiscriminators.h`
- Purpose: declares a function pass that adds DWARF path discriminators to IR debug locations so same line/column sites on different CFG paths remain distinguishable.
- Important symbols: `AddDiscriminatorsPass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: new pass manager only; operates at `Function` granularity and fits into debug-info-preservation / profile-quality pipelines.
- Risks/study notes: header exposes no knobs, so behavior is entirely implementation-driven; study how it updates `PreservedAnalyses` and what debug metadata it mutates.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/AssumeBundleBuilder.h`
- Purpose: utilities for turning facts implied by existing IR into `llvm.assume` bundles so later transformations can preserve knowledge after moving/deleting instructions.
- Important symbols/config: global CLI toggle `EnableKnowledgeRetention`; `buildAssumeFromInst`, `salvageKnowledge`, `simplifyRetainedKnowledge`; passes `AssumeSimplifyPass` and `AssumeBuilderPass`.
- Dependencies/integration: tied to `AssumeBundleQueries`, `AssumptionCache`, `DominatorTree`, and `AssumeInst`; intended as a salvage layer around aggressive CFG/IR rewrites.
- Risks/study notes: comments warn that failing to pass `AssumptionCache` can silently stale the cache; cross-block reasoning is optional via `DominatorTree`, so behavior may differ materially depending on analyses supplied.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/BasicBlockUtils.h`
- Purpose: large utility surface for CFG surgery, block deletion/merging/splitting, PHI maintenance, and conditional-control-flow synthesis.
- Important symbols/config: deletion helpers (`DeleteDeadBlock[s]`, `EliminateUnreachableBlocks`), merge/split helpers (`MergeBlockIntoPredecessor`, `SplitCriticalEdge`, `SplitBlock*`, `SplitEdge`, `SplitCallBrEdge`), PHI/debug helpers, `CriticalEdgeSplittingOptions` builder flags, and control-flow insertion helpers (`SplitBlockAndInsertIfThen*`, loop builders, lane iteration).
- Dependencies/integration: heavily coupled to `DominatorTree`/`DomTreeUpdater`, `LoopInfo`, `MemorySSAUpdater`, `MemoryDependenceResults`, `PostDominatorTree`, `CycleInfo`, BPI/BFI, and EH constructs.
- Risks/study notes: many APIs mutate IR and multiple analyses simultaneously; several overloads are marked deprecated in favor of `DomTreeUpdater`; comments call out invalid cases like splitting critical edges from `IndirectBrInst`, and preserving LCSSA/loop-simplify is conditional on option settings.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/BreakCriticalEdges.h`
- Purpose: declares a pass that breaks all critical CFG edges by inserting intermediary blocks.
- Important symbols: `BreakCriticalEdgesPass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: thin wrapper pass over CFG splitting utilities; optional pass in the new PM.
- Risks/study notes: header notes CFG invalidation but possible dominator-tree updates; useful mainly for passes that cannot handle critical edges directly.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/BuildLibCalls.h`
- Purpose: declares helpers for creating, validating, and attributing libcalls and overloaded math/runtime calls in optimization/codegen-prep passes.
- Important symbols/config: attribute inference (`inferNonMandatoryLibFuncAttrs`), declaration materialization (`getOrInsertLibFunc` templates), availability checks (`isLibFuncEmittable`, `hasFloatFn`, `getFloatFn`), and a broad set of `emit*` builders for string/memory/stdio/allocation/math/operator-new calls.
- Dependencies/integration: depends on `TargetLibraryInfo`, `DataLayout`, `IRBuilderBase`, and LLVM `LibFunc` classification; central for passes that lower idioms into target-supported library calls.
- Risks/study notes: many helpers assume specific operand/result types in comments rather than typesystem-enforced wrappers; attribute handling distinguishes mandatory vs non-mandatory attrs, and `markRegisterParameterAttributes` is explicitly approximate for simple signatures only.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/BypassSlowDivision.h`
- Purpose: declares an optimization that replaces expensive div/rem instructions with guarded fast paths using narrower/faster division when profitable.
- Important symbols/config: `DivRemMapKey` plus `DenseMapInfo` specialization for memoizing signedness/dividend/divisor tuples; `bypassSlowDivision(BasicBlock*, DenseMap<unsigned,unsigned> BypassWidth, ...)`.
- Dependencies/integration: interacts with `DomTreeUpdater`, `LoopInfo`, and LLVM `ValueHandle` infrastructure; meant for per-basic-block transforms guided by target-specific width map.
- Risks/study notes: API comment warns it may add new blocks immediately after the input block, so callers must not iterate naively over newly-created blocks; empty/tombstone keys encode sentinel signedness via `nullptr` pairs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CallGraphUpdater.h`
- Purpose: adapter that hides differences between old call graph handling and new `LazyCallGraph`-based CGSCC infrastructure.
- Important symbols: lifecycle methods `initialize`, `finalize`, plus mutation helpers `removeFunction`, `reanalyzeFunction`, `registerOutlinedFunction`, `replaceFunctionWith`.
- Dependencies/integration: stores pointers to `LazyCallGraph`, SCC, CGSCC/FAM managers, and update result objects; destructor auto-calls `finalize()`.
- Risks/study notes: dead functions in COMDATs are tracked separately because removal legality depends on whole-COMDAT fate; because cleanup happens lazily/finally, misordered lifetime or forgotten initialization can produce partial updates.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CallPromotionUtils.h`
- Purpose: utilities for promoting indirect calls to direct or guarded direct calls, including devirtualization patterns.
- Important symbols: legality check `isLegalToPromote`, direct rewrite `promoteCall`, guarded rewrites `promoteCallWithIfThenElse`, vtable-based promotion `promoteCallWithVTableCmp`, heuristic helper `tryPromoteCall`, and generic predicated clone `versionCallSite`.
- Dependencies/integration: uses `CallBase`, `Function`, `CastInst`, `MDNode`, contextual profiling (`PGOContextualProfile`), and vtable address-point constants.
- Risks/study notes: type matching allows only exact or bitcast-compatible signatures; guarded promotion explicitly clones CFG around the callsite, so downstream passes must handle new branches/blocks and profile metadata.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CanonicalizeAliases.h`
- Purpose: declares a module pass that canonicalizes aliases.
- Important symbols: `CanonicalizeAliasesPass::run(Module&, ModuleAnalysisManager&)`.
- Dependencies/integration: module-level optional pass, likely affecting symbol/linkage surfaces rather than local IR.
- Risks/study notes: header is intentionally minimal; exact alias canonical form and preserved analyses must be learned from implementation.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CanonicalizeFreezeInLoops.h`
- Purpose: declares a loop pass that canonicalizes `freeze` instructions inside loops.
- Important symbols: `CanonicalizeFreezeInLoopsPass::run(Loop&, LoopAnalysisManager&, LoopStandardAnalysisResults&, LPMUpdater&)`.
- Dependencies/integration: loop-pass-manager entry point with full standard loop analyses available.
- Risks/study notes: freeze semantics are subtle around poison/undef; any canonicalization here is correctness-sensitive even if superficially “cleanup”.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Cloning.h`
- Purpose: broad cloning/inlining/extraction support for modules, functions, blocks, loops, profiles, metadata, and noalias scopes.
- Important symbols/config: module/function/block cloning APIs, `ClonedCodeInfo` (tracks calls, memprof metadata, dynamic allocas, operand-bundle callsites, simplification status), `CloneFunctionChangeType`, `InlineFunctionInfo`, inlining entry points (`CanInlineCallSite`, `InlineFunction`, `InlineFunctionImpl`), loop cloning helpers, and noalias-scope clone/adaptation APIs.
- Dependencies/integration: touches `ValueMapper`, `AssumptionCache`, `InlineCost`, BFI/PSI, `AAResults`, `OptimizationRemarkEmitter`, contextual profile, `LoopInfo`, `DominatorTree`, debug metadata, and noalias metadata.
- Risks/study notes: API surface distinguishes exact clone vs clone-and-prune; metadata cloning rules change across modules and may implicitly upgrade “local changes” to broader metadata cloning when debug info references `DISubprogram`; many callers must maintain/consume `VMap` correctly.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CodeExtractor.h`
- Purpose: outlines a region of basic blocks into a standalone function, replacing the region with a call and plumbing inputs/outputs/allocas/lifetimes.
- Important symbols/config: `CodeExtractorAnalysisCache` caches allocas/clobber info; `CodeExtractor` constructor has many policy switches (`AggregateArgs`, BFI/BPI/AC, varargs, alloca handling, allocation/deallocation placement, suffix, zero-AS aggregate args, force-void-single-output); main APIs are `isEligible`, `findInputsOutputs`, `findAllocas`, `extractCodeRegion`.
- Dependencies/integration: depends on CFG dominance, BFI/BPI, assumption cache, `IRBuilder`, alloca/lifetime analysis, and outlined function construction/body emission/replacer-call insertion.
- Risks/study notes: header explicitly says only `extractCodeRegion` preserves the analysis cache; eligibility around varargs and allocas is nuanced; control-flow normalization may split returns and sever PHIs, so this is a high-impact transform.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CodeLayout.h`
- Purpose: declares profile-guided layout algorithms for block/function ordering.
- Important symbols/config: CFG node-edge data types `EdgeT`/`EdgeCount`; ExtTSP APIs (`computeExtTspLayout`, `calcExtTspScore`); cache-directed sort with `CDSortConfig` tuning cache geometry, chain size, and locality scoring.
- Dependencies/integration: pure algorithmic utilities over arrays of sizes/counts/call offsets; independent of core IR classes.
- Risks/study notes: APIs assume nodes are indexed `[0, |V|)` and current order is identity; score/layout quality is heuristic and profile-dependent, so callers need stable mapping from IR entities to integer node IDs.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CodeMoverUtils.h`
- Purpose: safety checks and helpers for moving instructions or whole blocks within a function.
- Important symbols: `isSafeToMoveBefore` overloads, `moveInstructionsToTheBeginning`, `moveInstructionsToTheEnd`, ordering predicates `nonStrictlyPostDominate` and `isReachedBefore`.
- Dependencies/integration: relies on `DominatorTree`, optional `PostDominatorTree`, `DependenceInfo`, and `ScalarEvolution`.
- Risks/study notes: file comment says work-in-progress and not ready for broad production use; APIs are proof-oriented and likely conservative, especially with block-wide movement and side effects.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ControlFlowUtils.h`
- Purpose: declares a “control-flow hub” builder that reroutes multiple branches through synthesized guard blocks and partially repairs PHIs.
- Important symbols/config: `ControlFlowHub`, nested `BranchDescriptor`, `addBranch`, `finalize(DTU, GuardBlocks, Prefix, MaxControlFlowBooleans)`.
- Dependencies/integration: works with `BasicBlock`, `DomTreeUpdater`; assumes direct `br` terminators only.
- Risks/study notes: header explicitly documents SSA breakage beyond PHI-edge rewrites and leaves full SSA restoration to the caller; also asserts unsupported control flow like `indirectbr`, `switch`, `callbr`.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CountVisits.h`
- Purpose: declares a function pass that counts visits, presumably keyed by names in a `StringMap`.
- Important symbols: `CountVisitsPass::run(...)` and private `StringMap<uint32_t> Counts`.
- Dependencies/integration: function-level optional pass using the new PM.
- Risks/study notes: state is stored on the pass object, so behavior depends on pass instance lifetime/reuse across functions; exact counting target is not exposed in the header.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/CtorUtils.h`
- Purpose: helper for pruning entries from `llvm.global_ctors`.
- Important symbols: `optimizeGlobalCtorsList(Module&, function_ref<bool(uint32_t, Function*)>)`.
- Dependencies/integration: module-level utility driven by a caller-supplied predicate on ctor priority and function.
- Risks/study notes: since the callback sees only priority and function, any policy requiring more ctor-record fields would need implementation knowledge; changing ctor lists affects startup order semantics.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/DXILUpgrade.h`
- Purpose: declares a module pass that upgrades DXIL-style metadata into LLVM-native constructs.
- Important symbols: `DXILUpgradePass::run(Module&, ModuleAnalysisManager&)`.
- Dependencies/integration: module-level optional pass for DirectX/DXIL ingestion/compatibility flows.
- Risks/study notes: metadata-to-IR upgrades are ABI/semantic sensitive; exact upgraded constructs are not visible here.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/DebugSSAUpdater.h`
- Purpose: expensive analysis utility that reconstructs live debug variable values using SSA construction over debug records.
- Important symbols: `DbgValueDef` (undef / memory / phi / metadata location), `DbgSSAPhi`, `DbgSSABlock`, `DebugSSAUpdater`, `DbgRangeEntry`, `SSAValueNameMap`, `DbgValueRangeTable`.
- Dependencies/integration: uses CFG predecessor/successor iterators, debug metadata/records (`DbgVariableRecord`, `DIExpression`, `DebugVariableAggregate`), generic SSAUpdater traits, and value handles/maps.
- Risks/study notes: comments explicitly say it is generally unsuitable for normal LLVM passes due to cost; `DbgValueDef` does not yet support `#dbg_assign`; PHIs here are abstract debug PHIs, not IR `PHINode`s.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Debugify.h`
- Purpose: framework for injecting synthetic debug info or checking preservation of original debug info around passes.
- Important symbols/config: `DebugInfoPerPass`, `DebugifyMode`, metadata apply/strip/collect/check functions, legacy pass constructors, new-PM passes (`NewPMDebugifyPass`, `NewPMCheckDebugifyPass`), statistics structs/maps, and instrumentation wrappers (`DebugifyEachInstrumentation`, `DebugifyCustomPassManager`).
- Dependencies/integration: bridges legacy and new PM, pass instrumentation callbacks, bitcode/printer pass exclusion, DI builders, module/function scope.
- Risks/study notes: synthetic and original-debug-info modes have different state plumbing; custom pass manager wraps most passes automatically except immutable/printing/bitcode writer passes, so pipeline composition can change behavior substantially.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/DeclareRuntimeLibcalls.h`
- Purpose: declares a module pass that materializes declarations for runtime libcalls.
- Important symbols: `DeclareRuntimeLibcallsPass::run(Module&, ModuleAnalysisManager&)`.
- Dependencies/integration: module-level optional pass, likely paired with transformations that introduced runtime libcall references.
- Risks/study notes: header is policy-free; actual declared set and target/library-awareness live in implementation.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/EntryExitInstrumenter.h`
- Purpose: function entry/exit instrumentation pass for `mcount`, `__cyg_profile_func_enter/exit`, and similar hooks.
- Important symbols/config: `EntryExitInstrumenterPass(bool PostInlining)`, `run`, `printPipeline`; `PostInlining` selects pre- vs post-inline behavior.
- Dependencies/integration: required function pass in the new PM; pipeline-printing support indicates explicit pass naming matters.
- Risks/study notes: entry/exit instrumentation timing relative to inlining is first-class API surface; instrumentation placement must preserve CFG/return semantics and any unwinding paths.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/EscapeEnumerator.h`
- Purpose: helper that enumerates all escape points from a function and can normalize them for finally-style cleanup insertion, including EH exits.
- Important symbols/config: `EscapeEnumerator(Function&, const char* CleanupBBName, bool HandleExceptions, DomTreeUpdater*)`, `IRBuilder<> *Next()`.
- Dependencies/integration: manipulates returns/unwinds and optionally rewrites calls into invokes, with optional dominator-tree updating.
- Risks/study notes: iterator-style API hides nontrivial CFG rewriting; `HandleExceptions` materially changes semantics because the helper may synthesize landing pads and exception edges.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Evaluator.h`
- Purpose: interpreter-like evaluator for LLVM IR functions that resolves SSA values to constants and tracks global memory mutations.
- Important symbols: `Evaluator::EvaluateFunction`, `getMutatedInitializers`, `getInvariants`; internal `MutableValue` / `MutableAggregate` model mutable aggregate state efficiently.
- Dependencies/integration: uses `DataLayout`, `TargetLibraryInfo`, `CallBase`, `GlobalVariable`, constant folding, temporary globals for allocas, and a call/value stack.
- Risks/study notes: object is single-use after failure per comment; destructor nulls leaked alloca addresses if users remain, treating those cases as undefined behavior; only mutations to globals are externally surfaced.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ExtraPassManager.h`
- Purpose: opt-in pass managers that run extra function/loop passes only if a marker analysis has been preserved.
- Important symbols/config: marker analysis template `ShouldRunExtraPasses<MarkerTy>`, `ExtraFunctionPassManager<MarkerTy>`, `ExtraLoopPassManager<MarkerTy>`.
- Dependencies/integration: plugs into new PM function and loop analysis invalidation rules; passes request extra work by preserving `MarkerTy`.
- Risks/study notes: managers always `abandon<MarkerTy>()` after running, making the trigger one-shot per pass boundary; marker invalidation is purely preservation-based, not value-based.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/FixIrreducible.h`
- Purpose: declares a function pass that converts irreducible control flow into loops.
- Important symbols: `FixIrreduciblePass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: optional function pass, likely using CFG normalization helpers like callbr/edge split utilities.
- Risks/study notes: irreducible-to-loop rewrites can be structurally invasive; exact loop form guarantees are not visible here.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/FunctionComparator.h`
- Purpose: semantic-ish comparator used by MergeFunctions to determine whether two functions are equivalent enough to share implementation.
- Important symbols: `GlobalNumberState` for stable global ordering across comparisons; `FunctionComparator::compare` and numerous fine-grained comparison helpers for signatures, blocks, constants, values, instructions, types, GEPs, metadata, attrs, and operand bundles.
- Dependencies/integration: depends on a wide swath of IR classes, metadata, atomics, constants, and value numbering; central to deduplication/merging logic.
- Risks/study notes: comments document a conservative total-ordering strategy rather than proof of semantic equivalence; relative numbering of locals/globals is part of correctness, and weak/global-linkage corner cases are explicitly discussed.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/FunctionImportUtils.h`
- Purpose: handles global/linkage/name processing required by ThinLTO function importing/exporting.
- Important symbols/config: `FunctionImportGlobalProcessing` with module/index/import set, `ClearDSOLocalOnDeclarations`, used-set/COMDAT rename tracking, and `run`; convenience entry point `renameModuleForThinLTO`.
- Dependencies/integration: tied to `ModuleSummaryIndex`, `GlobalValue` linkage/renaming, COMDATs, GUID sets, and ThinLTO import/export policy.
- Risks/study notes: ELF `dso_local` clearing is target-mode sensitive and intentionally conservative for PIC; locals may need promotion/renaming, but some are non-renamable (`llvm.used`-related validation in debug builds).

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/GlobalStatus.h`
- Purpose: computes summary facts about a global/thread-local variable from its uses.
- Important symbols: `isSafeToDestroyConstant`; `GlobalStatus` fields for comparison/load/store/accessing-function/atomic-ordering facts; `StoredType` state machine and `analyzeGlobal`.
- Dependencies/integration: uses `StoreInst`, `Function`, `AtomicOrdering`; useful for global-opt style reasoning.
- Risks/study notes: comments say results become inaccurate if address is taken; tracked “stored once” optimization only applies to scalar globals.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/GuardUtils.h`
- Purpose: helpers for lowering and strengthening guard-based control flow.
- Important symbols: `makeGuardControlFlowExplicit`, `widenWidenableBranch`, `setWidenableBranchCond`.
- Dependencies/integration: operates on `CallInst` guards, `CondBrInst`, `Function`, and deopt intrinsics; complements widenable-branch analysis.
- Risks/study notes: explicit-lowering can preserve or discard widenable semantics depending on `UseWC`; branch rewrites are semantic, not cosmetic, because they encode facts known on taken paths.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/HelloWorld.h`
- Purpose: example function transformation pass declaration.
- Important symbols: `HelloWorldPass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: optional pass; mainly scaffolding/reference for pass authoring.
- Risks/study notes: no behavior is exposed here beyond pass shape.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/IRNormalizer.h`
- Purpose: declares a function pass that rewrites LLVM IR into a more normalized canonical form.
- Important symbols/config: `IRNormalizerOptions` with `PreserveOrder`, `RenameAll`, `FoldPreOutputs`, `ReorderOperands`; `IRNormalizerPass` stores options immutably and exposes `run(...) const`.
- Dependencies/integration: function-level optional pass, likely useful for testing/diffing/IR comparison.
- Risks/study notes: options change semantic-adjacent presentation details like renaming and operand reordering; “fold pre-outputs” suggests normalization may alter instruction structure, not just names.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/InjectTLIMappings.h`
- Purpose: declares a function pass that injects VFABI mappings derived from `TargetLibraryInfo`.
- Important symbols: `InjectTLIMappings::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: links TLI knowledge into function attributes, presumably for vectorizer/libcall interop.
- Risks/study notes: file/header name typo (`InjectTLIMAppings`) is cosmetic but worth noting when searching; behavior depends on target library mappings, not intrinsic IR facts alone.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/InstructionNamer.h`
- Purpose: function pass that assigns names to anonymous instructions.
- Important symbols: `InstructionNamerPass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: simple optional utility pass, useful for diagnostics/testing/readability.
- Risks/study notes: naming changes affect textual IR stability and test baselines, but not semantics.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/InstructionWorklist.h`
- Purpose: worklist container used by InstCombine and similar iterative simplification passes.
- Important symbols: primary queues `Worklist`, `WorklistMap`, reverse-processed `Deferred`; APIs `add`, `push`, `remove`, `removeOne`, `pushUsersToWorkList`, `handleUseCountDecrement`, `zap`.
- Dependencies/integration: depends on `Instruction`, `Value`, LLVM debug logging, and `SmallSetVector`/`DenseMap`.
- Risks/study notes: `add` defers processing order while `push` behaves like a stack; nulling removed slots avoids compaction, so consumers must use provided APIs rather than inspect internals; `zap` asserts full cleanup.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Instrumentation.h`
- Purpose: shared helpers/options for instrumentation passes including GCOV, frontend PGO, sanitizer coverage, indirect-call promotion, and debug-aware IR building.
- Important symbols/config: module flag check, entry-block split prep, string-global/comdat/large-section helpers; option structs `GCOVOptions`, `InstrProfOptions`, `SanitizerCoverageOptions`; `pgo::promoteIndirectCall`; `InstrumentationIRBuilder` auto-attaches debug locations.
- Dependencies/integration: spans `Module`, `Function`, `IRBuilder`, `Triple`, `OptimizationRemarkEmitter`, `Comdat`, profiling/runtime metadata, and debug info.
- Risks/study notes: many options are low-level ABI/runtime contract toggles (`NoRedZone`, `Atomic`, sampling, trace mode bits); `PrepareToSplitEntryBlock` exists specifically because some instructions must remain in entry blocks.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/IntegerDivision.h`
- Purpose: declares scalar integer division/remainder expansion routines for targets lacking native support.
- Important symbols: `expandRemainder`, `expandDivision`, plus “up to 32 bits” and “up to 64 bits” variants.
- Dependencies/integration: operates on `BinaryOperator` div/rem instructions; suitable for legalization or target-specific lowering prep.
- Risks/study notes: comments say current implementation is derived from compiler-rt algorithms and may later specialize further; APIs replace the original IR op in place.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/KCFIHash.h`
- Purpose: helpers for parsing, formatting, and computing 32-bit KCFI type IDs from mangled type names.
- Important symbols/config: `KCFIHashAlgorithm { xxHash64, FNV1a }`, `parseKCFIHashAlgorithm`, `stringifyKCFIHashAlgorithm`, `getKCFITypeID`.
- Dependencies/integration: lightweight string/hash utility for control-flow-integrity tooling and metadata emission.
- Risks/study notes: unrecognized algorithm names default to `xxHash64`, which is convenient but can hide misconfiguration if not validated by callers.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LCSSA.h`
- Purpose: declares the loop-closed SSA transformation pass.
- Important symbols: `LCSSAPass::run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: function-level pass that inserts redundant exit PHIs to simplify subsequent loop transforms.
- Risks/study notes: pass intentionally introduces trivially-dead PHIs; downstream simplifiers are expected to clean them up.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LibCallsShrinkWrap.h`
- Purpose: declares a function pass that shrink-wraps library calls.
- Important symbols: `LibCallsShrinkWrapPass`, static `name()`, `run(Function&, FunctionAnalysisManager&)`.
- Dependencies/integration: optional function pass; likely rewrites control flow around libcalls to reduce cold-path overhead.
- Risks/study notes: no knobs are exposed here, so profitability/legality criteria are implementation-defined.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/Local.h`
- Purpose: dense collection of local simplification, DCE, CFG cleanup, debug-info salvage, metadata merge, stack demotion, alignment inference, and assorted helper utilities.
- Important symbols/config: constant-folding/DCE (`ConstantFoldTerminator`, `isInstructionTriviallyDead`, recursive delete helpers), CFG transforms (`MergeBasicBlockIntoOnlyPred`, `TryToSimplifyUncondBranchFromEmptyBlock`, `simplifyCFG`, `FlattenCFG`, `foldBranchToCommonDest`), SSA-to-stack demotion (`DemoteRegToStack`, `DemotePHIToStack`), alignment APIs, invoke/call rewrites, debug lowering/salvage/replace utilities, reachability cleanup, metadata combiners, sanitizer/libcall helpers, operand-replace predicates, `inferAttributesFromOthers`, and `OverflowTracking`.
- Dependencies/integration: ties together `DomTreeUpdater`, `MemorySSAUpdater`, `AssumptionCache`, `TargetLibraryInfo`, `TargetTransformInfo`, `DIBuilder`, debug record APIs, `SimplifyCFGOptions`, and many IR classes.
- Risks/study notes: this is a cornerstone utility header with correctness-sensitive routines across many subsystems; several APIs require caller-supplied analyses for cache/tree consistency, and debug-info preservation functions have strict dominance/use-before-def constraints.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LockstepReverseIterator.h`
- Purpose: templated iterator for walking multiple blocks in reverse instruction order in lockstep, optionally tolerating uneven block lengths.
- Important symbols/config: `LockstepReverseIterator<EarlyFailure>`, `NoActiveBlocksOption`, `ActiveBlocksOption`, `reset`, `isValid`, `operator*`, `getActiveBlocks`, `restrictToBlocks`, `operator--`, `operator++`.
- Dependencies/integration: depends on `BasicBlock`, `Instruction`, `SmallSetVector`; suitable for pattern matching or block comparison across structurally similar regions.
- Risks/study notes: `EarlyFailure=true` and `false` materially change semantics and available APIs; iterator skips terminators by starting at first non-terminator predecessor of the terminator.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LongestCommonSequence.h`
- Purpose: header-only implementation of Myers diff for longest common subsequence / shortest edit script matching.
- Important symbols/config: templated `longestCommonSequence` over location/function-anchor pairs, caller-supplied match predicate and callback for matched locations.
- Dependencies/integration: pure algorithm over `ArrayRef`/vectors and callbacks; comment says it is used for stale profile fuzzy matching between IR and profile callsite anchors.
- Risks/study notes: header name has a typo (`SEQEUNCE`); implementation stores full trace for backtracking, acceptable here because expected anchor counts are small.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopConstrainer.h`
- Purpose: machinery for constraining a loop’s iteration space to a subrange by carving out pre/main/post loops.
- Important symbols/config: `LoopStructure` captures a restricted canonical loop form (single latch/exiting block plus canonical IV components); `LoopConstrainer::SubRanges`; internal clone/range-rewrite/preheader/PHI-rewrite helpers; `run()` entry point.
- Dependencies/integration: depends on `Loop`, `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `ValueMapper`, `CondBrInst`, `PHINode`; expects loop pass manager callback to register new loops.
- Risks/study notes: only a narrow class of loops is supported, formalized by `LoopStructure::parseLoopStructure`; comments highlight temporary invalid IR during cloning/rewrite phases, so analysis preservation is delicate.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopPeel.h`
- Purpose: loop peeling utilities and heuristics, not a pass.
- Important symbols/config: legality checks `canPeel`, `canPeelLastIteration`; transform `peelLoop`; heuristic helpers `gatherPeelingPreferences` and `computePeelCount`.
- Dependencies/integration: uses `Loop`, `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `AssumptionCache`, `TargetTransformInfo`, `ValueToValueMapTy`.
- Risks/study notes: first-iteration and last-iteration peeling are distinct modes with separate legality; preserving LCSSA is caller-controlled and affects transform cost/cleanup.

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LoopRotationUtils.h`
- Purpose: utility entry point for loop rotation, converting loops to bottom-tested form and optionally simplifying latches.
- Important symbols/config: `LoopRotation(...)` with many policy knobs: `RotationOnly`, header-size `Threshold`, `IsUtilMode`, `PrepareForLTO`, `CheckExitCount`.
- Dependencies/integration: requires/uses `LoopInfo`, `TargetTransformInfo`, `AssumptionCache`, `DominatorTree`, `ScalarEvolution`, `MemorySSAUpdater`, and `SimplifyQuery`.
- Risks/study notes: profitability and legality are intertwined in the single API; `IsUtilMode` bypasses profitability heuristics, which is useful for manual utility use but can over-rotate if misapplied.
