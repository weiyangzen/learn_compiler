## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopUtils.cpp`
Purpose: shared loop-transformation utility layer for CFG surgery, loop metadata, trip-count/probability handling, reduction construction, runtime alias checks, exit-value rewriting, and partial-IV-condition discovery.

Important symbols/configuration:
- `formDedicatedExitBlocks`, `deleteDeadLoop`, `breakLoopBackedge` mutate loop CFG while coordinating `DominatorTree`, `LoopInfo`, optional `MemorySSA`, and `ScalarEvolution`.
- Metadata helpers: `addStringMetadataToLoop`, `makeFollowupLoopID`, `getOptionalElementCountLoopAttribute`, plus transform-hint queries such as `hasUnrollTransformation`, `hasVectorizeTransformation`, `hasLICMVersioningTransformation`.
- Profiling/trip count: `estimateLoopTripCount`, `getLoopEstimatedTripCount`, `setLoopEstimatedTripCount`, `getLoopProbability`, `setLoopProbability`; behavior is gated in part by external `ProfcheckDisableMetadataFixes`.
- Reduction helpers map `RecurKind` to intrinsics/opcodes and build scalar/shuffle/loop reductions: `getReductionIntrinsicID`, `createMinMaxOp`, `getShuffleReduction`, `expandReductionViaLoop`, `createSimpleReduction`, `createOrderedReduction`.
- Runtime checking: `addRuntimeChecks`, `addDiffRuntimeChecks`; pointer-bound expansion may hoist checks across an outer loop.
- Exit rewriting: `rewriteLoopExitValues` computes SCEV exit values and rewrites LCSSA phis, optionally aggressively if `canLoopBeDeleted`.

Dependencies:
- Heavy coupling to LLVM analyses and IR mutation helpers: `LoopInfo`, `ScalarEvolution`, `MemorySSA`, `DomTreeUpdater`, `LoopAccessAnalysis`, `SCEVExpander`, profiling metadata utilities, debug-info support.
- Relies on loop-simplify/LCSSA invariants in many entry points.

Integration role:
- Foundational utility implementation used by many loop passes; this file centralizes correctness-sensitive update patterns so individual transforms can reuse them instead of reimplementing CFG/metadata/analysis maintenance.

Risks:
- Many routines assume exact loop shapes: unique exits, single latch, dedicated exits, LCSSA, or specific latch branch form. Callers that violate preconditions will trip asserts or get silent no-op behavior.
- `deleteDeadLoop` is especially delicate: CFG rewiring, PHI rewriting, unreachable-use poisoning, debug record relocation, MSSA/DT/LI teardown must stay ordered.
- Metadata-based trip count/probability logic mixes legacy branch weights with loop metadata; nested/shared latch cases are explicitly restricted.
- SCEV-based exit rewriting can be skipped for “high cost” expansions or hard in-loop users, so profitability/correctness hinges on conservative filters.

Study notes:
- Read `deleteDeadLoop`, `rewriteLoopExitValues`, and `hasPartialIVCondition` first; they show the file’s dominant pattern: prove structural preconditions, mutate IR, then explicitly repair analyses/metadata.
- The reduction section is a useful map between recurrence kinds and scalar/vector lowering strategies.
- The runtime-check helpers connect LoopAccessAnalysis pointer groups to emitted IR conditions.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LoopVersioning.cpp`
Purpose: implements loop versioning around runtime alias/SCEV predicates, creating checked and unchecked loop clones and optionally annotating the optimized clone with no-alias metadata.

Important symbols/configuration:
- `LoopVersioning::versionLoop` emits mem/SCEV runtime checks in the preheader, splits the preheader, clones the loop with preheader, and branches between original and cloned variants.
- `addPHINodes` repairs uses of loop-defined values outside the loop by creating/augmenting exit phis spanning both versions.
- `prepareNoAliasMetadata`, `annotateLoopWithNoAlias`, `getNoAliasMetadataFor`, `annotateInstWithNoAlias` convert runtime pointer checking groups into alias scopes/noalias metadata.
- Hidden flag `loop-version-annotate-no-alias` controls metadata attachment.
- `runImpl` only versions innermost loops that are simplify+rotated and have runtime pointer or SCEV predicates, excluding convergent-op loops.

Dependencies:
- Depends on `LoopAccessInfo`/`RuntimePointerChecking`, `ScalarEvolution`, `LoopInfo`, `DominatorTree`, cloning utilities, and loop helpers from `LoopUtils.cpp`.

Integration role:
- Serves as the transformation layer between loop-access analysis results and concrete CFG duplication, giving later passes a speculative no-alias path.

Risks:
- Comment notes cloned form does not fully preserve `LoopSimplify` because both versions join at one exit; code repairs dedicated exits afterward but shape sensitivity remains.
- After versioning it clears `LAIs`, signaling analysis invalidation across the function.
- No-alias metadata is only as precise as pointer-group mapping; missed or mismapped pointers reduce benefit or risk unsound assumptions if upstream analysis is wrong.

Study notes:
- The central sequence is: build check -> split preheader -> clone -> conditional branch -> repair exit phis -> re-form dedicated exits.
- The metadata preparation logic is compact and shows how alias scopes are synthesized from runtime disambiguation groups.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerAtomic.cpp`
Purpose: lowers atomic cmpxchg/RMW operations into plain load/compute/store sequences for environments where true atomicity is intentionally discarded.

Important symbols/configuration:
- `lowerAtomicCmpXchgInst` uses `buildCmpXchgValue` to load original value, compare, select replacement, store, then rebuild the `{old, success}` aggregate result.
- `buildAtomicRMWValue` implements each `AtomicRMWInst::BinOp` with ordinary IR operations, including wrap/saturating and floating-point variants.
- `lowerAtomicRMWInst` creates non-atomic load/store and replaces uses with the original loaded value; enables constrained FP mode when the function has `StrictFP`.

Dependencies:
- Only IR building APIs; no analysis dependencies.

Integration role:
- Utility for late lowering or targets/runtimes that cannot or do not need to preserve atomic semantics.

Risks:
- Semantics are intentionally weaker: synchronization, atomicity, and memory ordering are dropped.
- `lowerAtomicRMWInst` does not preserve alignment/atomic metadata from the original memory ops; this is acceptable only under the pass’s non-preemptible assumption.
- FP RMW lowering depends on builder constrained-FP configuration for strict functions.

Study notes:
- `buildAtomicRMWValue` is the key lookup table for how each atomic opcode is scalarized.
- This file is semantically simple but high impact because it changes concurrency behavior, not just code shape.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerGlobalDtors.cpp`
Purpose: replaces `@llvm.global_dtors` with constructor-registered wrappers that call `__cxa_atexit`, moving destructor semantics into standard runtime registration.

Important symbols/configuration:
- `runImpl` validates the `llvm.global_dtors` array shape `(int, ptr, ptr)`, groups entries by priority and associated object, synthesizes `call_dtors...` and `register_call_dtors...` helpers, and appends the registration helpers to `@llvm.global_ctors`.
- Declares/uses `__cxa_atexit` and `__dso_handle`.
- Special-case: if `__cxa_atexit` is exactly defined and its first arg is unused, the pass treats it like a stub and just erases `llvm.global_dtors`.
- Provides both legacy and new PM pass wrappers, preserving CFG analyses when changed.

Dependencies:
- Module-level IR construction plus `appendToGlobalCtors`.

Integration role:
- Normalizes global destructor handling into explicit IR/runtime calls, useful for targets/toolchains expecting ctor-based registration.

Risks:
- Input validation is intentionally narrow; malformed or non-canonical `llvm.global_dtors` is ignored rather than rewritten.
- Grouping behavior preserves order within priority and associated-object runs only as represented in the initializer.
- Failure path on `__cxa_atexit` registration traps immediately, which is correct but intentionally harsh.

Study notes:
- The grouping map structure captures the exact lowering policy: priority first, then contiguous associated-object batches.
- Good file for understanding LLVM’s module-level lowering style and legacy/new PM coexistence.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerIFunc.cpp`
Purpose: replaces uses of ELF ifuncs by lowering them via a global-ctor-based helper path.

Important symbols/configuration:
- `LowerIFuncPass::run` is minimal: early-exits if the module has no ifuncs, otherwise calls `lowerGlobalIFuncUsersAsGlobalCtor(M, {})` and invalidates all analyses.

Dependencies:
- `ModuleUtils.h` for the actual lowering helper; this file is just the pass entry point.

Integration role:
- Thin adapter exposing ifunc lowering as a pass in the utils library.

Risks:
- Almost all semantics live in the external helper, so this file itself documents little beyond pass-level invalidation policy.
- Since it returns `PreservedAnalyses::none()` on any lowering, callers should expect broad module changes.

Study notes:
- Treat this as a dispatch shim, not the implementation of the lowering algorithm.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerInvoke.cpp`
Purpose: converts `invoke` to `call` plus direct branch, for targets/pipelines that do not support unwind edges.

Important symbols/configuration:
- `runImpl` scans terminators, replaces each `InvokeInst` with a `CallInst` carrying over function type, callee, operand bundles, calling convention, attributes, and debug loc.
- Inserts unconditional branch to normal dest, removes predecessor from unwind dest, erases the invoke, and updates `NumInvokes`.
- Exposes legacy pass ID `LowerInvokePassID` and a new-PM pass.

Dependencies:
- Pure IR rewrite; no analysis dependencies declared in the new PM wrapper.

Integration role:
- Prepares IR for unwindless backends or simplified codegen pipelines.

Risks:
- Exception semantics are discarded completely; unwind destinations become dead code only if later CFG cleanup runs.
- Any consumers expecting EH structure after this pass will break.

Study notes:
- The important detail is preservation of call attributes/bundles/debug info while deleting the exceptional edge.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerMemIntrinsics.cpp`
Purpose: expands memcpy/memmove/memset/memset.pattern and atomic memcpy intrinsics into loops and straight-line IR, with TTI-driven access widths and optional profile-informed branch metadata.

Important symbols/configuration:
- Core loop skeleton builder: `insertLoopExpansion`, which creates main/residual loop CFG and returns insertion/index points.
- Helpers `getRuntimeLoopRemainder` and `getRuntimeLoopUnits` optimize trip-count arithmetic.
- Memcpy: `createMemCpyLoopKnownSize`, `createMemCpyLoopUnknownSize`; attach alias-scope/noalias metadata when overlap is proven impossible.
- Memmove: `createMemMoveLoopKnownSize`, `createMemMoveLoopUnknownSize`; choose forward/backward copy via pointer comparison and may cast pointers to a common address space.
- Memset: `createMemSetLoopKnownSize`, `createMemSetLoopUnknownSize`, `createMemSetPatternLoop`; `createMemSetSplat` builds widened splat values.
- Entry points: `expandMemCpyAsLoop`, `expandMemMoveAsLoop`, `expandMemSetAsLoop`, `expandMemSetPatternAsLoop`, `expandAtomicMemCpyAsLoop`.
- External `ProfcheckDisableMetadataFixes` affects average-trip-count use and branch weight emission.

Dependencies:
- `TargetTransformInfo` drives lowering types and residual decomposition.
- Optional `ScalarEvolution` helps prove memcpy non-overlap.
- Uses profile metadata utilities and basic block splitting helpers.

Integration role:
- Common backend-independent lowering path from memory intrinsics into explicit IR, used when a target or later pass wants loops instead of intrinsics/libcalls.

Risks:
- Correctness depends on subtle distinctions between type store size and alloc size; the file explicitly avoids GEP-by-element when sizes differ.
- Memmove across different address spaces is only lowered when aliasing or addrspacecast legality is understood.
- Atomic memcpy lowering supports only non-vector loop op types and sizes divisible by element size.
- Branch weights are heuristic/profile-derived; wrong metadata affects profitability, not correctness.

Study notes:
- `insertLoopExpansion` is the reusable CFG generator; most other routines just fill the produced loop bodies.
- The memmove lowering is the most complex part because it must preserve overlap semantics and residual ordering.
- The comments around store-vs-alloc size are important for ABI-correct byte coverage.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerSwitch.cpp`
Purpose: lowers `switch` into a balanced binary tree of conditional branches, clustering adjacent cases with the same destination and exploiting range knowledge to reduce checks.

Important symbols/configuration:
- Data structures: `IntRange`, `CaseRange`, `CaseVector`, `CaseCmp`.
- `Clusterify` collects non-default cases, sorts them, and merges adjacent equal-destination cases into ranges.
- `NewLeafBlock` emits equality/range comparisons for a leaf and repairs successor/default phis.
- `SwitchConvert` recursively builds the binary search tree with signed pivot comparison and optional unreachable-gap tightening.
- `ProcessSwitchInst` coordinates case clustering, default reachability reasoning, bound inference via `computeKnownBits` and `LazyValueInfo`, default replacement when default is unreachable, and final CFG replacement.
- `LowerSwitch` walks blocks, rewrites switches, and deletes newly dead default blocks.

Dependencies:
- Uses `AssumptionCache`, `LazyValueInfo`, known-bits/range reasoning, CFG/phi helpers, and both legacy/new PM plumbing.

Integration role:
- Provides a generic fallback lowering for targets or stages that do not want to carry `switch` further down the pipeline.

Risks:
- PHI repair is intricate because multiple original switch edges can collapse or split; `FixPhis` correctness is central.
- Signed/unsigned reasoning is mixed deliberately in places; bounds and range compression rely on careful APInt semantics.
- The pass skips truly unreachable switch blocks to avoid leaving malformed successor phis.

Study notes:
- Read `Clusterify`, then `NewLeafBlock`, then `SwitchConvert`; that gives the full shape of the lowering.
- The “default unreachable” path is a notable optimization: it converts uncovered ranges into unreachable intervals and may pick the most popular case as the synthetic default.

## `sources/llvm-project/llvm/lib/Transforms/Utils/LowerVectorIntrinsics.cpp`
Purpose: lowers a unary vector intrinsic call into an elementwise scalar loop over the vector lanes.

Important symbols/configuration:
- `lowerUnaryVectorIntrinsicAsLoop`:
  - splits the original block into pre-loop / loop / post-loop,
  - computes runtime lane count with `CreateElementCount`,
  - uses PHIs for index and partially rewritten vector,
  - extracts each element, calls the scalar intrinsic declaration matching the vector intrinsic ID, inserts the result back, and loops until all elements are processed.

Dependencies:
- `IRBuilder`, `Module`, and intrinsic lookup only.

Integration role:
- Simple scalarization helper for vector intrinsics when no direct lowering is available or desired.

Risks:
- The loop accumulates by repeatedly reinserting into a PHI-carried vector, which is straightforward but may be expensive before later optimization.
- This routine is limited to unary vector intrinsics and assumes the intrinsic ID can be reused for the scalar element form.

Study notes:
- The use of `CreateElementCount` means it handles scalable vector lengths structurally, unlike many fixed-width-only helpers elsewhere.

## `sources/llvm-project/llvm/lib/Transforms/Utils/MatrixUtils.cpp`
Purpose: creates tiled loop nests for matrix lowering utilities.

Important symbols/configuration:
- `TileInfo::CreateLoop` synthesizes a canonical three-block loop (`header`, `body`, `latch`) with an `i64` induction variable, step/bound compare, branch weights, DT updates, and `LoopInfo` membership updates.
- `TileInfo::CreateTiledLoops` stacks three such loops for columns, rows, and inner dimension, wiring child-loop relationships and storing headers/latches/indices into `ColumnLoop`, `RowLoop`, and `KLoop`.
- External `ProfcheckDisableMetadataFixes` disables branch-weight emission.

Dependencies:
- Requires `DomTreeUpdater`, `LoopInfo`, `IRBuilder`, and profiling metadata helpers.

Integration role:
- Shared construction primitive for matrix intrinsic lowering or tiled code generation passes.

Risks:
- `CreateLoop` assumes the preheader already ends in an unconditional branch and rewires it directly.
- Induction variable type is hardcoded to `i64`; callers must ensure bounds/steps are provided consistently.
- Loop exit condition is `Inc != Bound`, so correctness depends on exact step/bound pairing rather than a generic `<` comparison.

Study notes:
- This is a skeleton builder, not a full matrix transform: it creates loop structure and exposes insertion points/IVs for a caller to fill.

## `sources/llvm-project/llvm/lib/Transforms/Utils/Mem2Reg.cpp`
Purpose: pass wrapper around `PromoteMemToReg`, repeatedly promoting entry-block allocas to SSA registers.

Important symbols/configuration:
- `promoteMemoryToRegister` scans the entry block up to the terminator, collects promotable `AllocaInst`s via `isAllocaPromotable`, calls `PromoteMemToReg`, and repeats until no candidates remain.
- Tracks `NumPromoted`.
- New PM `PromotePass` preserves CFG analyses on change; legacy pass requires `AssumptionCacheTracker` and `DominatorTreeWrapperPass`.

Dependencies:
- `PromoteMemToReg`, `DominatorTree`, `AssumptionCache`.

Integration role:
- Canonical utility pass exposing mem2reg promotion as a standard transform.

Risks:
- Only entry-block allocas are considered, matching mem2reg expectations; non-entry or non-promotable allocas are untouched.
- The repeated scan loop implies promotion can expose new promotable allocas in the same function.

Study notes:
- The file is intentionally thin; most substantive behavior lives in `PromoteMemToReg`.
- Useful as the reference for pass manager wiring and preservation guarantees, not for the SSA construction algorithm itself.

## `sources/llvm-project/llvm/lib/Transforms/Utils/MemoryOpRemark.cpp`
Purpose: emits optimization remarks describing memory operations, with a specialized `AutoInitRemark` mode for instructions tagged `auto-init`.

Important symbols/configuration:
- `MemoryOpRemark::canHandle` recognizes stores, memory intrinsics, and known libc memory calls from `TargetLibraryInfo`.
- `visit` dispatches to `visitStore`, `visitIntrinsicCall`, `visitCall`, or `visitUnknown`.
- Remark construction is parameterized by `diagnosticKind()` through `makeRemark`, allowing analysis or missed remarks.
- Helpers gather richer context:
  - `visitSizeOperand` for constant byte counts,
  - `visitPtr` and `visitVariable` for underlying object names/sizes using globals, debug declarations, allocas, or dereferenceable bytes,
  - `inlineVolatileOrAtomicWithExtraArgs` serializes volatile/atomic/inlined state.
- `AutoInitRemark` narrows handling to instructions annotated with `"auto-init"` metadata and customizes message/remark names.

Dependencies:
- `OptimizationRemarkEmitter`, debug info APIs, value tracking, `TargetLibraryInfo`.

Integration role:
- Reporting/diagnostic layer rather than transformation logic; surfaces what memory writes/copies were emitted and what objects they touch.

Risks:
- Report quality depends on debug info and underlying-object recovery; otherwise names collapse to `<unknown>` or size-only output.
- Only constant size operands are reported numerically in many call cases.
- The handler set is explicit; unfamiliar memory-affecting instructions fall back to generic remarks.

Study notes:
- This file is a good map of how LLVM optimization remarks are structured and enriched with serialized key/value arguments.
- `visitPtr` is the most informative path for understanding how source-level variable names are recovered.

## `sources/llvm-project/llvm/lib/Transforms/Utils/MemoryTaggingSupport.cpp`
Purpose: shared support for stack memory-tagging implementations such as HWASan and AArch64 stack tagging, covering lifetime analysis, interesting-alloca discovery, debug annotation, and platform-specific helpers.

Important symbols/configuration:
- Lifetime/reachability helpers:
  - `forAllReachableExits` finds return/lifetime_end sites where untagging must happen.
  - `isSupportedLifetime` rejects problematic lifetime-start/end interleavings.
  - `getUntagLocationIfFunctionExit` identifies exit instructions, including musttail returns.
- `StackInfoBuilder::visit` collects interesting allocas, lifetime intrinsics, debug variable records, returns, and `canReturnTwice` calls into `Info`.
- `StackInfoBuilder::getAllocaInterestingness` filters to static, sized, non-zero, non-promotable, non-`inalloca`, non-`swifterror` allocas, optionally excluding stack-safe ones via `StackSafetyInfo`.
- `alignAndPadAlloca` rewrites allocas to larger aligned/padded structs while preserving metadata and flags.
- Platform/register helpers: `readRegister`, `getPC`, `getFP`, `getDarwinSlotPtr`, `getAndroidSlotPtr`.
- Debug/tag helpers: `annotateDebugRecords` prepends DWARF tag-offset ops; `incrementThreadLong` advances a thread-local ring-buffer pointer with architecture-specific wrap rules.

Dependencies:
- CFG reachability, post-dominators, loop info, stack safety analysis, debug-info records, intrinsic builders, and target triple handling.

Integration role:
- Provides the non-policy substrate used by concrete memory-tagging passes to locate allocas, compute instrumentation points, and update debug/TLS state correctly.

Risks:
- Lifetime correctness is subtle; helper predicates deliberately reject unsupported patterns instead of risking mis-tagging.
- `alignAndPadAlloca` replaces the alloca type with a struct, so any consumer assumptions about the original allocated type must be mediated through the rewritten uses.
- Platform helpers encode ABI-specific details, especially Darwin/Android TLS slot access and ring-buffer wrap encoding.

Study notes:
- The most useful entry points are `StackInfoBuilder::visit` and `getAllocaInterestingness`; they define the selection model for instrumentation.
- `incrementThreadLong` is worth reading with its comment; it encodes nontrivial pointer-wrap arithmetic tied to runtime layout.
