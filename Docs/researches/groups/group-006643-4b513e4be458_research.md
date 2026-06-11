## `sources/llvm-project/llvm/lib/Transforms/Coroutines/MaterializationUtils.cpp`
- Purpose: builds per-use DAGs of rematerializable instructions that cross coroutine suspend points, then clones those defs near the resumed use instead of forcing spills into the coroutine frame.
- Important symbols: `RematGraph`/`RematNode` model operand dependencies; `rewriteMaterializableInstructions()` clones in reverse-postorder and patches final uses; `defaultMaterializable()` limits default remat candidates to cheap pure ops like casts, GEPs, binary/cmp/select; `doRematerializations()` discovers suspend-crossing candidates via `SuspendCrossingInfo`.
- Dependencies/integration: depends on `SuspendCrossingInfo::isDefinitionAcrossSuspend`, LLVM graph traversal (`GraphTraits`, `ReversePostOrderTraversal`), and coroutine spill discovery conventions from `SpillUtils.h`; runs as part of coroutine frame construction to reduce frame pressure.
- Risks: constructor/add-node flow is easy to misread because the graph is keyed by the final use while recursively examining operand defs; remat insertion around `AnyCoroSuspendInst` is block-structure-sensitive; PHI handling assumes a single incoming value and erases the PHI after replacement.
- Study notes: the two-phase rewrite is the core correctness trick: clone internal defs first, defer patching the final use until all remats exist to avoid interfering with overlapping rematerialization groups.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/SpillUtils.cpp`
- Purpose: identifies values/allocas that must survive suspension, rewrites special coroutine allocas, and computes legal spill insertion points.
- Important symbols: `isLocalAlloca()` uses CFG reachability to detect allocas bounded before suspend; `lowerNonLocalAlloca()` converts `coro.alloca.alloc` to runtime allocation/deallocation; `AllocaUseVisitor` tracks aliases, escapes, writes-before-`coro.begin`, and whether an alloca must move to the frame; `collectSpills*` routines populate `SpillInfo`; `getSpillInsertionPt()` handles awkward CFG/EH placement cases.
- Dependencies/integration: tightly coupled to coroutine IR (`CoroAllocaAllocInst`, `CoroBeginInst`, suspend/end intrinsics), dominator info, CFG utilities, and `SuspendCrossingInfo`; feeds the coroutine frame-layout/lowering passes with spill and frame-alloca facts.
- Risks: alias recreation before/after `coro.begin` only supports known constant offsets and calls `report_fatal_error` on unknown offsets; lifetime-start-based reasoning is disabled for some ABIs due to infinite-loop issues; EH/catchswitch insertion logic is structurally delicate.
- Study notes: `AllocaUseVisitor` is the dense part worth tracing first; it answers three separate questions at once: frame residency, pre-begin writes needing copy-in, and alias rebuilding after `coro.begin`.

## `sources/llvm-project/llvm/lib/Transforms/Coroutines/SuspendCrossingInfo.cpp`
- Purpose: precomputes block-level dataflow so coroutine passes can cheaply ask whether a path from block/value definition to use crosses a suspend point.
- Important symbols: `SuspendCrossingInfo::BlockData` stores `Consumes`, `Kills`, `AlwaysKill`, `NeverKill`, `KillLoop`, `Changed`; `hasPathCrossingSuspendPoint()` and `hasPathOrLoopCrossingSuspendPoint()` are the public queries; `computeBlockData<Initialize>()` is the forward dataflow engine.
- Dependencies/integration: constructed from normalized coroutine suspend/end blocks; used by rematerialization and spill collection to decide whether values must be recreated or stored in the frame.
- Risks: explicitly invalidated by CFG mutations because it indexes blocks through a stable mapping; correctness depends on normalization assumptions that `coro.suspend` and `coro.end` live in their own tiny blocks.
- Study notes: `AlwaysKill` marks suspend/save barriers, `NeverKill` marks `coro.end`, and `KillLoop` preserves the special case where returning to the same block still implies a suspend-crossing loop.

## `sources/llvm-project/llvm/lib/Transforms/HipStdPar/CMakeLists.txt`
- Purpose: defines the `LLVMHipStdPar` component library build.
- Important configuration: library source is `HipStdPar.cpp`; headers come from `llvm/Transforms/HipStdPar`; depends on generated intrinsics and `LLVMAnalysis`; links `Analysis`, `Core`, `Support`, `TransformUtils`.
- Dependencies/integration: this is the registration/build hook that makes the HIP standard parallelism transformation passes available to LLVM.
- Risks: minimal here; the meaningful constraint is that pass code expects analysis and transform utility components already linked.
- Study notes: this file confirms the pass is self-contained in one translation unit and analysis-heavy rather than target-backend-heavy.

## `sources/llvm-project/llvm/lib/Transforms/HipStdPar/HipStdPar.cpp`
- Purpose: implements three module passes for HIP stdpar offload: accelerator code selection, allocation interposition, and math call/intrinsic fixups.
- Important symbols: `HipStdParAcceleratorCodeSelectionPass::run()` marks AMDGPU kernel roots and prunes unreachable code; `maybeHandleGlobals()` either validates TLS/global support or rewrites globals through a symbol indirection table; `HipStdParAllocationInterpositionPass::run()` replaces known alloc/free/new/delete entry points using `ReplaceMap`/`HiddenMap`; `HipStdParMathFixupPass::run()` rewrites problematic math libcalls/intrinsics to `__hipstdpar_*`.
- Dependencies/integration: uses call graph analysis, IR mutation utilities, module global helpers, diagnostics, and runtime ABI conventions such as `__hipstdpar_symbol_indirection_table` and replacement runtime symbol names.
- Risks: indirect calls are intentionally not treated as reachable, so aggressive dead stripping is a documented limitation; unsupported `thread_local` usage hard-fails by diagnosing and clearing the module; indirection-table validation is shape-based and will clear the module on mismatch; constant-expression use chains are only supported for GEP/addrspacecast/ptrtoint.
- Study notes: the file mixes policy and ABI glue. The runtime naming tables (`ReplaceMap`, `HiddenMap`, `MathLibToHipStdPar`) are effectively the external contract, while `clearModule()` is the fail-closed behavior when the device subset is violated.

## `sources/llvm-project/llvm/lib/Transforms/IPO/AlwaysInliner.cpp`
- Purpose: implements LLVM’s always-inline-only module inliner, plus handling for `flatten` functions.
- Important symbols: `AlwaysInlineImpl()` drives both old and new pass managers; `TryInline` wraps `InlineFunction`, emits ORE remarks, and invalidates analyses; `NeedFlattening` triggers a local call-site worklist that recursively inlines callees into `flatten` functions; legacy/new PM pass wrappers are both present.
- Dependencies/integration: depends on AA, assumption cache, PSI, TLI, TTI, inline cost/advisor utilities, and module dead-function cleanup (`filterDeadComdatFunctions`); sits in IPO pipeline as a targeted early inliner.
- Risks: flattening avoids only direct recursion back to the root function and otherwise relies on standard inline viability checks; comdat cleanup is deferred and filtered carefully; presplit coroutines are skipped entirely.
- Study notes: unlike the general inliner, this pass is attribute-driven. The `flatten` path is broader than `always_inline`: it keeps chasing newly exposed call sites after each successful inline.

## `sources/llvm-project/llvm/lib/Transforms/IPO/Annotation2Metadata.cpp`
- Purpose: converts Clang’s `@llvm.global.annotations` entries into per-instruction `!annotation` metadata, but only when annotation remarks are enabled.
- Important symbols: `convertAnnotation2Metadata()` validates the global shape loosely, extracts function and annotation string from 4-field structs, and calls `Instruction::addAnnotationMetadata()` on every instruction in the target function.
- Dependencies/integration: depends on LLVM IR constants/globals plus `OptimizationRemarkEmitter::allowExtraAnalysis`; this is a lightweight IPO pass that enriches IR for later remark/reporting consumers.
- Risks: very shape-dependent on the emitted `llvm.global.annotations` layout and silently skips malformed entries; it annotates every instruction in a function, which is broad and intentionally tied to whole-function annotate usage.
- Study notes: the pass is conservative about doing any work at all; if remark infrastructure is not requesting `"annotation-remarks"`, it returns preserved analyses unchanged.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ArgumentPromotion.cpp`
- Purpose: promotes internal pointer arguments to by-value scalars when uses prove they are read-only or otherwise safely scalarizable, including limited aggregate splitting.
- Important symbols: `findArgParts()` is the main legality analysis over loads/stores/GEPs/recursive calls; `allCallersPassValidPointerForArgument()` and `isArgUnmodifiedByAllCalls()` establish safety for unconditional caller-side loads; `doPromotion()` builds a new function signature/body, rewrites all call sites, reconstructs allocas in the callee, then runs mem2reg; `promoteArguments()` and `ArgumentPromotionPass::run()` integrate with CGSCC/LazyCallGraph.
- Dependencies/integration: uses AA, TTI ABI compatibility checks, dereferenceability/value-tracking queries, ORE, dominator tree, mem2reg, and CGSCC update machinery; this is a canonical IPO scalarization pass that can enable later simplifications and dead-alloca elimination.
- Risks: restricted to local-linkage, non-variadic, non-`inalloca`, non-`musttail`-sensitive functions; recursive cases reject pointer-typed promoted parts; legality is intentionally conservative around volatile/atomic ops, unknown users, overlapping offsets, scalable types, and ABI incompatibility.
- Study notes: the transformation is signature-rewriting, not just local RAUW. The subtle part is safety: promotion introduces unconditional loads in callers, so the pass must prove those loads either already execute in the callee’s entry path or are valid/aligned at every call site.
