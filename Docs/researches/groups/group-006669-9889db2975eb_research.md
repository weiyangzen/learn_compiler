## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/SanitizerCoverage.cpp`
- Purpose: module-level IR instrumentation pass for sanitizer coverage; adds per-block/edge hooks, compare/div/gep/load/store tracing, optional PC/control-flow tables, and runtime init ctors.
- Important symbols/config: many `cl::opt` flags feed `OverrideFromCL`; `ModuleSanitizerCoverage` owns callback declarations, per-function section arrays, gating state, and target-specific section naming; `instrumentModule` is the top-level driver.
- Dependencies/integration: relies on dominator/postdominator analyses for block pruning, `SpecialCaseList` allow/block filtering, `ModuleUtils` for ctors/used lists, and target triple/data layout for ABI/section details; inserts runtime calls like `__sanitizer_cov_*`.
- Risks/study notes: behavior is highly target-format-sensitive (`COFF`/`MachO`/ELF start-stop symbols, COMDAT, constructor retention); pruning logic intentionally skips unreachable/catchswitch/full-dominator blocks; gated callbacks only support `trace-pc-guard`/`trace-cmp`; stack-depth mode mixes TLS globals, frameaddress intrinsic, and callback-threshold heuristics.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ThreadSanitizer.cpp`
- Purpose: function/module ThreadSanitizer instrumentation pass; inserts runtime calls for memory accesses, atomics, memintrinsics, and function entry/exit.
- Important symbols/config: hidden CLI flags gate memory/atomic/memintrinsic/volatile/read-before-write behavior; `ThreadSanitizer::initialize` declares the `__tsan_*` ABI surface for sized, unaligned, volatile, compound, and atomic operations.
- Dependencies/integration: uses `TargetLibraryInfo` for attributes and libc classification, `EscapeEnumerator` for exit/unwind coverage, capture tracking to omit non-captured allocas, and module ctor insertion for `__tsan_init`.
- Risks/study notes: pass rewrites atomics and memintrinsics destructively (`eraseFromParent` after replacement), only supports access sizes 1/2/4/8/16 bytes, skips non-zero address spaces and `swifterror`, and treats some atomic visibility cases conservatively to preserve race semantics.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/TypeSanitizer.cpp`
- Purpose: TypeSanitizer pass that tracks/validates TBAA-derived memory types via shadow memory or outlined runtime helpers.
- Important symbols/config: outlined mode is default (`ClOutlineInstrumentation`); key runtime ABI includes `__tysan_check`, `__tysan_instrument_mem_inst`, `__tysan_instrument_with_shadow_update`, and `__tysan_set_shadow_type`; type descriptors are synthesized as globals from TBAA metadata.
- Dependencies/integration: consumes `MemoryLocation` TBAA tags, `TargetLibraryInfo`, module metadata `llvm.tysan.globals`, and sanitizer ctor/init helpers; shadow mapping depends on `__tysan_shadow_memory_address` and `__tysan_app_memory_mask`.
- Risks/study notes: if descriptor generation fails the pass gives up early for that function; anonymous type identity is hash-based over member names/offsets; non-outlined mode emits intricate shadow-state CFG with mismatch/unknown/interior-byte checks; only address-space-0 accesses are handled.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfileCollector.cpp`
- Purpose: small plugin-dispatch implementation for value-profile candidate collection.
- Important symbols/config: `PluginChain` recursively instantiates plugins from `VP_PLUGIN_LIST`; `ValueProfileCollectorImpl` is just `PluginChainFinal`.
- Dependencies/integration: depends on `ValueProfilePlugins.inc` for registered collectors and `InstrProfValueKind` to dispatch by profile kind.
- Risks/study notes: plugin ordering is compile-time macro order; `get` appends into caller-owned vectors, so duplicate candidates or overlapping plugins are possible unless plugins self-police.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfileCollector.h`
- Purpose: public utility API for passes that need to discover value-profiling sites.
- Important symbols/config: `CandidateInfo` couples the profiled value, insertion point, and annotated instruction; collector is move/copy disabled and hides implementation behind `unique_ptr`.
- Dependencies/integration: intended for PGO instrumentation users; depends only on `InstrProfValueKind`, `Function`, and `TargetLibraryInfo`.
- Risks/study notes: header emphasizes evaluation-point vs use-point distinction, which is the main correctness constraint when writing plugins.

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ValueProfilePlugins.inc`
- Purpose: concrete plugin set for `ValueProfileCollector`, covering memop sizes, indirect-call targets, and vtable targets.
- Important symbols/config: `MemIntrinsicPlugin`, `IndirectCallPromotionPlugin`, and `VTableProfilingPlugin`; `VP_PLUGIN_LIST` registers them.
- Dependencies/integration: uses `InstVisitor`, `TargetLibraryInfo`, `IndirectCallVisitor` helpers, and external flag `MemOPOptMemcmpBcmp` for `memcmp`/`bcmp` profiling.
- Risks/study notes: vtable profiling skips sites whose next legal insertion point is missing; memop plugin intentionally ignores constant lengths; registration is textual macro-based, so adding/removing plugins changes collector behavior globally.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ARCRuntimeEntryPoints.h`
- Purpose: lazy declaration/cache for Objective-C ARC runtime intrinsics used by ARC transforms.
- Important symbols/config: `ARCRuntimeEntryPointKind` enumerates supported ARC operations; `ARCRuntimeEntryPoints::get` maps them to LLVM ObjC intrinsics via `Intrinsic::getOrInsertDeclaration`.
- Dependencies/integration: requires module initialization through `init(Module*)`; used by ARC optimization/contract passes instead of hardcoding repeated declaration lookups.
- Risks/study notes: this is strictly intrinsic-based, not arbitrary symbol lookup; callers must initialize before use or hit assertions.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/BlotMapVector.h`
- Purpose: insertion-ordered map/vector hybrid with a non-erasing `blot` operation.
- Important symbols/config: `DenseMap<KeyT,size_t>` indexes into a `std::vector<pair<KeyT,ValueT>>`; `blot` zeroes the stored key and removes the map entry without compacting.
- Dependencies/integration: generic utility for ARC code that needs deterministic iteration without invalidating iterators.
- Risks/study notes: iteration must tolerate tombstones (`KeyT()`); `empty()` assumes `Map.empty()==Vector.empty()`, so blotting leaves the container non-empty by vector size until `clear()`.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/CMakeLists.txt`
- Purpose: defines the `LLVMObjCARCOpts` component library build.
- Important symbols/config: compiles ARC core/opts/expand/contract plus dependency/provenance helpers; depends on `intrinsics_gen`; links against `Analysis`, `Core`, `Support`, `TargetParser`, and `TransformUtils`.
- Dependencies/integration: exposes headers under `${LLVM_MAIN_INCLUDE_DIR}/llvm/Transforms`; component name is `ObjCARC`.
- Risks/study notes: this file is the authoritative visible boundary for which ObjCARC sources belong to the library in this subset.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/DependencyAnalysis.cpp`
- Purpose: ARC-specific dependence queries for deciding when retain/release/autorelease transformations are safe.
- Important symbols/config: core predicates are `CanAlterRefCount`, `CanDecrementRefCount`, `CanUse`, `Depends`, and CFG walker `findDependencies`; `findSingleDependency` is the exported single-hit query.
- Dependencies/integration: depends on `ProvenanceAnalysis`, `AAResults` through `PA`, ARC instruction classification helpers, and CFG predecessor/successor walks.
- Risks/study notes: analysis is intentionally conservative around unknown calls, autorelease pools, and atomic visibility; `findDependencies` only returns success when visited predecessors are postdominated in a way that avoids unsafe cross-path assumptions.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/DependencyAnalysis.h`
- Purpose: declaration surface for ARC dependence analysis.
- Important symbols/config: `DependenceKind` distinguishes positive-retain-count, autorelease-pool, retain-count-change, and retain/autorelease fusion constraints.
- Dependencies/integration: interfaces all take `ProvenanceAnalysis&` plus ARC-classified instructions/values; header also provides inline overload for `CanDecrementRefCount`.
- Risks/study notes: API is narrowly scoped to ARC pair-removal/formation safety, not general dependence analysis.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARC.cpp`
- Purpose: shared ObjCARC helper implementation, especially creation/removal of bundled retain/claim RV calls and EH-color-aware call insertion.
- Important symbols/config: `createCallInstWithColors` preserves funclet operand bundles; `BundledRetainClaimRVs` inserts synthetic RV calls after invokes and later folds/erases them in its destructor.
- Dependencies/integration: uses ARC attached-call bundle metadata, EH coloring utilities, `ARCRuntimeEntryPoints`, and `EraseInstruction` semantics from the ARC helpers.
- Risks/study notes: destructor has semantic side effects, including rewriting bundle operands from `RetainRV` to `ClaimRV` and forcing annotated calls to `notail`; lifetime/RAII ordering matters.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARC.h`
- Purpose: common ARC helper declarations and inline utilities shared across ARC passes.
- Important symbols/config: `EraseInstruction` replaces forwarding/noop-on-null call uses before deleting; `getreturnRVOperand`, `getEquivalentPHIs`, `getRVInstMarker`, `createCallInstWithColors`, and `BundledRetainClaimRVs` are key utilities.
- Dependencies/integration: ties together ARC analysis utils, ObjCARC util helpers, EH personality handling, and local dead-instruction cleanup.
- Risks/study notes: `EraseInstruction` assumes specific ARC call semantics and will assert if used on the wrong instruction kind; bundled RV bookkeeping mixes IR mutation and operand-bundle surgery.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCContract.cpp`
- Purpose: late ARC contraction pass that fuses low-level ARC call patterns into stronger runtime forms and redoes return-value optimizations.
- Important symbols/config: `ObjCARCContract` drives peepholes such as `retain -> retainRV`, `retain+autorelease -> fused retainAutorelease`, release/load/store/retain -> `objc_storeStrong`, and attached-call bundle handling; `UseObjCClaimRV` and `useClaimRuntimeCall` gate claim-RV generation by target/OS.
- Dependencies/integration: relies heavily on `DependencyAnalysis`, `ProvenanceAnalysis`, AA, dominator tree, EH funclet colors, and `BundledRetainClaimRVs`; exposed as both legacy and new PM pass.
- Risks/study notes: correctness hinges on strict adjacency/dominance and ARC semantic assumptions; store-strong contraction is single-basic-block and alias-analysis sensitive; CFG may change due to critical-edge splitting for invokes.

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ObjCARCExpand.cpp`
- Purpose: early ARC normalization pass that undoes frontend-emitted “returns argument verbatim” optimizations to simplify later ARC analysis.
- Important symbols/config: `runImpl` scans instructions and for retain/autorelease family calls replaces all uses with the original argument.
- Dependencies/integration: guarded by `EnableARCOpts` and `ModuleHasARC`; preserves CFG analyses because it only rewrites SSA uses.
- Risks/study notes: this intentionally defers the low-level optimization until the contract pass; it only rewrites uses and does not delete the ARC calls here, so later passes must clean up redundant instructions.
