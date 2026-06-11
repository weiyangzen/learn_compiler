## `sources/llvm-project/llvm/lib/Transforms/Utils/BuildLibCalls.cpp`
- Purpose: central utility for describing, creating, and annotating libcalls in LLVM IR. It both infers function attributes for known `LibFunc`s and emits canonical `CallInst`s for string/memory/math/allocator/runtime helper calls.
- Important symbols: `inferNonMandatoryLibFuncAttrs`, `getOrInsertLibFunc`, `isLibFuncEmittable`, `emitLibCall`, many `emit*` helpers (`emitStrLen`, `emitMalloc`, `emitUnaryFloatFnCall`, etc.). The file also defines many attribute setters (`setOnlyReadsMemory`, `setRetDoesNotAlias`, `setAllocKind`, `setWillReturn`, etc.) and `STATISTIC`s for inferred attributes.
- Dependencies/configuration: heavily depends on `TargetLibraryInfo` for libfunc availability, naming, ABI extension attributes, `size_t`/`int` widths, and float-function mapping; uses `MemoryEffects`, `DataLayout`, `IRBuilderBase`, and `MemoryBuiltins` helpers (`isLibFreeFunction`, `isReallocLikeFn`).
- Integration role: shared lowering/optimization infrastructure. Passes can emit libcalls without hardcoding symbol names/types/ABI quirks, and can enrich existing declarations with aliasing/memory/noreturn/nocallback/alloc-family metadata that later analyses and transforms consume.
- Risks: the giant `switch (TheLibFunc)` is correctness-sensitive. Overstating memory behavior, capture behavior, or `nofree`/`willreturn` on a target-specific libc implementation can miscompile. There are also ABI-sensitive details around i32 extension attributes and register-parameter marking.
- Study notes: pay attention to the distinction between mandatory signature shaping in `getOrInsertLibFunc` and non-mandatory semantic inference in `inferNonMandatoryLibFuncAttrs`. The post-switch `setDoesNotFreeMemory` step intentionally waits until alloc/free/realloc classification is known.

## `sources/llvm-project/llvm/lib/Transforms/Utils/BypassSlowDivision.cpp`
- Purpose: rewrites expensive integer `div`/`rem` into a fast-path using narrower unsigned division when operands are proven or tested to fit a smaller width.
- Important symbols: `FastDivInsertionTask`, `QuotRemPair`, `QuotRemWithBB`, `DivCacheTy`, `BypassWidthsTy`, `bypassSlowDivision`. Key methods are `getValueRange`, `isHashLikeValue`, `insertOperandRuntimeCheck`, and `insertFastDivAndRem`.
- Dependencies: uses `KnownBits`/`computeKnownBits` for range reasoning, `SplitBlock` and CFG utilities for control-flow insertion, plus optional `DomTreeUpdater` and `LoopInfo` maintenance when new blocks are created.
- Integration role: a localized CFG/IR peephole for targets where small-width division is materially cheaper. It caches quotient/remainder pairs per basic block so matching div/rem ops can share the transformed computation.
- Risks: the optimization assumes the fast path is only valid for non-negative values fitting `BypassType`; signed handling is conservative. CFG surgery must keep dominator and loop info in sync. The heuristic that treats XOR/multiply-by-large-constant/PHI chains as hash-like can skip profitable cases, but is designed to avoid unprofitable control flow.
- Study notes: there are three main modes: full in-place narrowing if both operands are known short, an unsigned-specialized path when only the dividend is known short, and a general two-block fast/slow split otherwise. Constant divisors are intentionally rejected in the control-flow case because later lowering may replace them with magic multiplies.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CMakeLists.txt`
- Purpose: build manifest for the `LLVMTransformUtils` component library.
- Important configuration: registers this directory’s `.cpp` files, including `BuildLibCalls.cpp`, `BypassSlowDivision.cpp`, cloning utilities, CFG helpers, loop utilities, libcall simplification support, and many other transform helpers.
- Dependencies: `DEPENDS intrinsics_gen`; `LINK_COMPONENTS` are `Analysis`, `Core`, `ProfileData`, `Support`, and `TargetParser`. `ADDITIONAL_HEADER_DIRS` expose both `llvm/Transforms` and `llvm/Transforms/Utils`.
- Integration role: this is the aggregation point that determines which utility implementations become part of the reusable transforms support library.
- Risks: if a utility source is missing here, it will not be built into `LLVMTransformUtils`; link-component drift can also surface as unresolved symbols or accidental layering violations.
- Study notes: useful as a subsystem map. The file shows `BuildLibCalls` and `BypassSlowDivision` belong to a broad, shared transforms-utility layer rather than to a single optimization pass.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CallGraphUpdater.cpp`
- Purpose: helper for updating call-graph state when transforms delete, replace, or outline functions, abstracting over “new” `LazyCallGraph` usage and the no-callgraph case.
- Important symbols: `CallGraphUpdater::finalize`, `reanalyzeFunction`, `registerOutlinedFunction`, `removeFunction`, `replaceFunctionWith`. Internal state referenced here includes `DeadFunctions`, `DeadFunctionsInComdats`, `ReplacedFunctions`, `LCG`, `FAM`, `AM`, `UR`, and `SCC`.
- Dependencies: uses `ValueAsMetadata::handleDeletion`, `PoisonValue`, `ModuleUtils::filterDeadComdatFunctions`, lazy call graph APIs, and analysis manager clearing/update hooks.
- Integration role: lets higher-level transforms defer actual deletion and preserve call-graph consistency, especially under CGSCC infrastructure where dead functions may need to remain until the traversal finishes.
- Risks: function teardown is delicate. Metadata uses are specially handled to avoid poisoning metadata operands; COMDAT members are filtered before deletion; replaced functions must not be double-processed as dead nodes in the lazy call graph.
- Study notes: `removeFunction` does not erase immediately; it drops the body, externalizes linkage, and queues cleanup. `finalize` is the point that either marks functions dead in `LCG` or physically erases them when no CGSCC-managed graph is active.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CallPromotionUtils.cpp`
- Purpose: utilities for turning indirect calls into guarded direct calls, plus legality checks and signature-fixup logic for call promotion.
- Important symbols: `versionCallSiteWithCond`, `versionCallSite`, `isLegalToPromote`, `promoteCall`, `promoteCallWithIfThenElse`, `promoteCallWithVTableCmp`, `tryPromoteCall`. Supporting helpers repair PHIs for invoke normal/unwind edges and create return-value PHIs/bitcasts.
- Dependencies: relies on IR mutation helpers (`SplitEdge`, `SplitBlockAndInsertIfThenElse`, `SplitBlockAndInsertIfThen`), `TypeMetadataUtils`/vtable lookup, `Loads.h` for available-value search, and contextual profile classes (`PGOContextualProfile`, `CtxProfAnalysis`, `InstrProfCallsite`).
- Integration role: common machinery for ICP-like transforms. It handles both structural CFG versioning and ABI/type adaptation when the promoted callee’s function type differs from the indirect call site.
- Risks: invoke and musttail cases are especially subtle. PHI fixups, unwind edges, cloned returns, and bitcast placement must respect IR invariants. `isLegalToPromote` is conservative around return/argument castability, `byval`/`inalloca`, varargs, musttail rules, and target-feature compatibility.
- Study notes: promotion is split cleanly into two phases: clone/version the call site under a condition, then mutate the cloned branch into a direct call. `tryPromoteCall` is a separate devirtualization-style fast path for stack-allocated objects with recoverable vtable constants.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CanonicalizeAliases.cpp`
- Purpose: flattens alias chains so aliases point closer to a base object instead of to another alias.
- Important symbols: `canonicalizeAlias(Constant *, bool &)`, `canonicalizeAliases(Module &)`, `CanonicalizeAliasesPass::run`.
- Dependencies: only uses core IR constant/module APIs. It recursively rewrites `GlobalAlias` aliasees and rebuilds `ConstantExpr`s with canonicalized operands.
- Integration role: a small module pass that simplifies alias structure for later optimization and ThinLTO workflows, especially at optimization levels where heavier global cleanup may not have run.
- Risks: this is intentionally partial canonicalization. It does not implement the stronger “all public names alias one private base object” form described in the header comment, so downstream code must not assume full normalization.
- Study notes: the recursion works through `ConstantExpr` wrappers, not just direct alias-to-alias links, which matters because aliasees may be wrapped in constant expressions.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CanonicalizeFreezeInLoops.cpp`
- Purpose: moves certain `freeze` operations out of loops, specifically around induction-variable update chains, so ScalarEvolution can reason about the recurrence more effectively.
- Important symbols: `CanonicalizeFreezeInLoopsImpl::run`, `InsertFreezeAndForgetFromSCEV`, `FrozenIndPHIInfo`, `canHandleInst`. The legacy `LoopPass` and new-pass-manager wrapper are both present.
- Dependencies: `InductionDescriptor::isInductionPHI`, `ScalarEvolution`, `DominatorTree`, `LoopInfo`, `LoopSimplify`, and `isGuaranteedNotToBeUndefOrPoison`.
- Integration role: canonicalization pass for loop-analysis friendliness. It rewrites induction PHIs and step instructions so loop-local freezes disappear, poison-generating flags are dropped if necessary, and compensating freezes are inserted in the preheader.
- Risks: semantics depend on poison handling. The pass only handles add/sub/mul stepping ops and explicitly drops poison-generating flags before pushing freezes through. It requires LoopSimplify form and updates `ScalarEvolution` incrementally via `forgetValue`.
- Study notes: candidate discovery is based on actual `FreezeInst` users of either the induction PHI or its step instruction. The transformation is intentionally narrow: if the step value is computed inside the loop, the PHI is skipped to avoid reintroducing another freeze in-loop.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CloneFunction.cpp`
- Purpose: main implementation of LLVM’s function/block cloning and clone-with-pruning infrastructure, including metadata/debug-info remapping, loop cloning helpers, and noalias-scope adaptation.
- Important symbols: `CloneBasicBlock`, `CloneFunctionAttributesInto`, `CloneFunctionMetadataInto`, `CloneFunctionBodyInto`, `CloneFunctionInto`, `CloneFunction`, `CloneAndPruneIntoFromInst`, `CloneAndPruneFunctionInto`, `cloneLoopWithPreheader`, `DuplicateInstructionsInSplitBetween`, plus noalias helpers and `mapAtomInstance`.
- Dependencies: broad IR and analysis surface: `ValueMapper`, debug info classes, `ConstantFoldInstruction`, `simplifyInstruction`, `DomTreeUpdater`, `LoopInfo`, `BasicBlockUtils`, `Local.h`, and intrinsic/strictfp support.
- Integration role: foundational utility used by inlining, outlining, partial cloning, loop transforms, and module cloning. It owns many of the invariants around operand remapping, block-address preservation, debug metadata handling, and selective DCE during cloning.
- Risks: extremely correctness-sensitive. Areas to watch are debug-info identity-vs-clone policy, remapping of block addresses and metadata, PHI repair after pruning, strictfp constrained-intrinsic rewriting, and post-clone CFG cleanup. Small mistakes here can silently corrupt IR.
- Study notes: there are two distinct cloning styles: exact cloning (`CloneFunctionInto`) and reachability/pruning cloning (`CloneAndPruneIntoFromInst`). The latter aggressively folds branches/switches, removes dead blocks, simplifies instructions, and then repairs PHIs/debug records after the CFG is finalized.

## `sources/llvm-project/llvm/lib/Transforms/Utils/CloneModule.cpp`
- Purpose: deep clone of an entire `Module`, with optional filtering of which global definitions should be copied as real definitions versus external references.
- Important symbols: `CloneModule(const Module&)`, overloads taking `ValueToValueMapTy` and `ShouldCloneDefinition`, and helper `copyComdat`.
- Dependencies: uses `ValueMapper`/`CloneFunctionInto`, plus core module/global/function/alias/ifunc APIs. The C API entrypoint `LLVMCloneModule` wraps the main routine.
- Integration role: module-level analog of function cloning. It creates placeholder globals/functions/aliases/ifuncs first, then clones function bodies, metadata, alias targets, ifunc resolvers, named metadata, global initializers, and COMDAT state once references can be resolved through `VMap`.
- Risks: cloning order matters. Aliases that are not cloned as definitions must be downgraded into external function/global declarations because aliases cannot model external references directly. The code also requires the source module to be fully materialized.
- Study notes: the `ShouldCloneDefinition` hook is the main policy seam. Functions/globals skipped by policy keep names/types but are converted to external references, while metadata for declarations is still copied explicitly because no body cloning occurs for them.
