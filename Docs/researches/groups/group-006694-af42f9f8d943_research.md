## `sources/llvm-project/llvm/lib/Transforms/Utils/MetaRenamer.cpp`
Purpose: module/function renaming utility that obscures original IR names after reduction. It can rename functions, globals, aliases, structs, arguments, basic blocks, and non-void instructions, or only instruction results via `-rename-only-inst`.

Important symbols/configuration: hidden CLI flags `rename-exclude-*-prefixes` define comma-separated skip lists; `RenameOnlyInst` switches to instruction-only mode; `metaNames[]`, `PRNG`, and `Renamer` generate deterministic metasyntactic names from a seed derived from `ModuleIdentifier`. `MetaRenameOnlyInstructions()`, `MetaRename(Function&)`, and `MetaRename(Module&, GetTLI)` are the main entry points.

Dependencies/integration: depends on `TargetLibraryInfo` to avoid renaming library calls and intrinsics, `TypeFinder` to enumerate struct types, and new PM plumbing in `MetaRenamerPass::run()`. It preserves analyses unconditionally.

Risks: preservation is optimistic if downstream users cache symbol names; exclusion parsing stops on an empty token, so malformed comma lists can silently truncate; struct/function renaming is deterministic but not collision-free in a semantic sense, relying on LLVM symbol uniquing. `main` is intentionally preserved for `lli`.

Study notes: useful to compare with passes that depend on symbol identity; note the explicit skip of `llvm.*`, names beginning with byte `1`, intrinsics, and libfuncs.

## `sources/llvm-project/llvm/lib/Transforms/Utils/MisExpect.cpp`
Purpose: emits diagnostics/remarks when `llvm.expect`-driven branch expectations disagree with profile data.

Important symbols/configuration: `PGOWarnMisExpect` enables warnings; `MisExpectTolerance` and `LLVMContext` diagnostics settings control the acceptable miss window. `verifyMisExpect()` computes the “likely” branch from expected weights, scales it against real totals, applies tolerance, and calls `emitMisexpectDiagnostic()` if profiled behavior falls short.

Dependencies/integration: consumes `MD_prof` branch weights through `extractBranchWeights()`/`hasBranchWeightOrigin()` from `ProfDataUtils`, uses `BranchProbability` for threshold scaling, and emits both `DiagnosticInfoMisExpect` and `OptimizationRemark`.

Risks: assumes expected weights identify one max-weight target and compares only that index; switch source-location handling is approximate and may point at the condition producer rather than the switch site; backend mode relies on `!expected` origin metadata to avoid false positives with repeatedly rewritten weights.

Study notes: the frontend/backend split matches the file header’s profiling assumptions. This is a pure checker utility, not a transform.

## `sources/llvm-project/llvm/lib/Transforms/Utils/ModuleUtils.cpp`
Purpose: shared module-level helpers for ctor/dtor lists, used lists, sanitizer ctor creation, KCFI tagging, embedded buffers, unique module IDs, comdat filtering, and ifunc lowering.

Important symbols/configuration: `appendToGlobalArray()`/`transformGlobalArray()` rebuild `llvm.global_ctors` and `llvm.global_dtors`; `appendToUsedList()`/`removeFromUsedList()` manage `llvm.used` and `llvm.compiler.used`; `setKCFIType()` derives hashes from module flags like `kcfi`, `kcfi-hash`, `kcfi-offset`, and `cfi-normalize-integers`; sanitizer helpers create init decls/ctors and optional weak-entry/version-check logic.

Dependencies/integration: heavy IR construction via `IRBuilder`, metadata via `MDBuilder`, hashing via `MD5`, KCFI hashing via `KCFIHash.h`, and linkage-sensitive mutation of globals/functions. `lowerGlobalIFuncUsersAsGlobalCtor()` integrates with loaders/codegen assumptions by replacing ifunc users with a ctor-initialized function-pointer table.

Risks: many helpers delete and recreate globals, so callers must not hold stale pointers; ifunc lowering only handles instruction users and parameterless resolver functions, leaving constant-expression users/unusual resolvers as unhandled; `getUniqueModuleId()` falls back to exported symbol names and returns empty if none qualify.

Study notes: this file is a grab-bag of low-level building blocks used by sanitizer, codegen-adjacent, and LTO-style utilities. The ctor/dtor rebuild pattern is reused repeatedly.

## `sources/llvm-project/llvm/lib/Transforms/Utils/MoveAutoInit.cpp`
Purpose: function pass that moves stores/memintrinsics marked with `"auto-init"` metadata from the entry block closer to actual clobbering uses, potentially removing unnecessary execution on cold/control-dependent paths.

Important symbols/configuration: `MoveAutoInitThreshold` limits MemorySSA user exploration per candidate; `hasAutoInitMetadata()` identifies annotated instructions; `writeToAlloca()` restricts candidates to writes into allocas; `usersDominator()` computes a safe dominated placement based on clobbering MemorySSA users and alias checks.

Dependencies/integration: relies on `DominatorTree`, `MemorySSA`, `MemorySSAUpdater`, `BatchAAResults`, CFG traversal, and `VerifyMemorySSA`. `MoveAutoInitPass::run()` preserves DT, MemorySSA, and CFG analyses when changed.

Risks: only entry-block annotated writes are considered; volatile writes are skipped; cycle handling is conservative and may give up on profitable motion; catchswitch blocks are specially avoided because of EH structural constraints. The threshold can cause non-moves on large MemorySSA fanouts.

Study notes: the pass is careful to avoid introducing extra executions, especially around loops. The reverse-order move plus `MemorySSAUpdater::moveToPlace()` maintains relative order and SSA consistency.

## `sources/llvm-project/llvm/lib/Transforms/Utils/NameAnonGlobals.cpp`
Purpose: assigns stable synthetic names to unnamed globals/aliases so ThinLTO and similar mechanisms can reference them.

Important symbols/configuration: `ModuleHasher` lazily MD5-hashes public, named, non-local functions and globals; `nameUnamedGlobals()` renames unnamed global objects and aliases to `anon.<modulehash>.<count>`.

Dependencies/integration: depends only on `Module`, `MD5`, and `ModuleUtils` include context. `NameAnonGlobalPass::run()` returns `none()` if names were added, otherwise preserves everything.

Risks: hash stability depends only on externally visible named functions/globals, so different anonymous sets in otherwise same exported surface can still share the same hash prefix; typo in API name (`nameUnamedGlobals`) is preserved as interface reality.

Study notes: intentionally minimal; it does not rename functions, only previously unnamed global objects and aliases.

## `sources/llvm-project/llvm/lib/Transforms/Utils/PredicateInfo.cpp`
Purpose: builds predicate-aware SSA copies that encode facts learned from branches, switches, and `llvm.assume`, enabling downstream analyses/transforms to reason about path-sensitive constraints.

Important symbols/configuration: `PredicateInfoBuilder` drives collection and renaming; `ValueDFS` plus `ValueDFS_Compare` sort defs/uses in dominator order without a full SSA renaming walk; `processBranch()`, `processSwitch()`, and `processAssume()` synthesize `PredicateBranch`, `PredicateSwitch`, `PredicateConditionAssume`, and `PredicateBundleAssume`; `materializeStack()` inserts no-op `BitCastInst` copies as actual IR anchors. `MaxCondsPerBranch` bounds condition decomposition.

Dependencies/integration: uses `DominatorTree`, `AssumptionCache`, pattern matching, `BumpPtrAllocator`, and custom predicate classes from the header. Printer/verifier passes build temporary predicate info and annotate IR output; `replaceCreatedSSACopys()` cleans up printer-created copies.

Risks: `verifyPredicateInfo()` is currently empty, so verifier pass is structural only; inserted “SSA copies” are real instructions and must be cleaned by clients that use temporary predicate info; deep logical chains are truncated at 8 visited conditions; several “TODO: make this an assertion” paths show tolerated imprecision in `RenamedOp`/constraint recovery.

Study notes: key idea is lazy materialization of predicate copies only when a dominated use appears. Also note separate handling of phi-edge uses (`LN_Last`) versus split-block or assume-local defs.

## `sources/llvm-project/llvm/lib/Transforms/Utils/ProfileVerify.cpp`
Purpose: test-oriented injector/verifier for profile metadata, primarily to make MD_prof dropping/corruption observable in LLVM tests.

Important symbols/configuration: `DefaultFunctionEntryCount`, `AnnotateSelect`, `WeightsForTest`, `SelectTrueWeight`, and `SelectFalseWeight` control synthesized profile data. `ProfileInjector::inject()` adds function entry counts, `select` weights, and terminator weights, either from `BranchProbabilityAnalysis` or a rotating prime table for deterministic test-friendly small integers. `ProfileVerifierPass` checks presence of required metadata and entry counts.

Dependencies/integration: uses `BranchProbabilityAnalysis`, `ProfDataUtils::setBranchWeights()`, module-to-function adaptor wrapping, and an ignore list populated from `llvm.global_ctors`/`llvm.global_dtors`.

Risks: verifier is presence-based, not semantic consistency checking; injector intentionally skips zero-entry functions and “asm-only” naked-inline-asm functions; target instructions benefiting from `MD_prof` are limited to conditional/switch/indirect/callbr terminators plus optional `select`.

Study notes: this file is about regression-test scaffolding, not optimization. The injector tries hard not to perturb BPI behavior by persisting whatever BPI already derives.

## `sources/llvm-project/llvm/lib/Transforms/Utils/PromoteMemoryToRegister.cpp`
Purpose: core `mem2reg` implementation: promotes promotable allocas to SSA registers by rewriting loads/stores, inserting PHIs, and preserving debug/assignment-tracking info.

Important symbols/configuration: `isAllocaPromotable()` defines admissible alloca uses; fast paths are `rewriteSingleStoreAlloca()` and `promoteSingleBlockAlloca()`; full SSA path uses `AllocaInfo`, `ForwardIDFCalculator`, `QueuePhiNode()`, `ComputeLiveInBlocks()`, and `RenamePass()`. Debug handling is extensive via `AssignmentTrackingInfo`, `DbgVariableRecord`, `ConvertDebugDeclareToDebugValue`, and `DVRAssignsToDelete`.

Dependencies/integration: depends on dominators, assumption cache, instruction simplification, value tracking, IDF, and debug-info subsystems. `PromoteMemToReg()` is the external entry point used widely by canonical optimization pipelines.

Risks: promotion only applies to a narrow use pattern; unresolved/unreachable cases are patched with poison incoming PHI values; metadata-to-assume conversion can introduce new `llvm.assume` or even unreachable side effects for `!noundef`+undef loads; debug-info maintenance is complex and correctness-sensitive.

Study notes: the implementation is performance-tuned around common cases and large blocks (`LargeBlockInfo`). The rename phase tracks both values and debug locations, and later iteratively simplifies inserted PHIs.

## `sources/llvm-project/llvm/lib/Transforms/Utils/RelLookupTableConverter.cpp`
Purpose: rewrites certain absolute pointer lookup tables into relative-offset tables plus `llvm.load.relative`, improving PIC-friendliness.

Important symbols/configuration: `LookupTableInfo` captures the computed variable index and table elements; `shouldConvertToRelLookupTable()` enforces a strict pattern: constant local `GlobalVariable`, one GEP user, one load user, 64-bit pointer elements, affine `GV + stride*index`, and all elements must be constant offsets from local constant globals. AArch64 and Darwin x86 targets force unnamed-addr dropping on targets to avoid known linker/backend issues.

Dependencies/integration: uses `ConstantFoldLoadFromConst`, `collectOffset()`, `IsConstantOffsetFromGlobal()`, target triple checks, and `TargetTransformInfo::shouldBuildRelLookupTables()`. The pass preserves CFG analyses when it changes IR.

Risks: deliberately rejects many real-world cases: multiple users, non-64-bit pointers, mutable targets, non-local/dso-preemptible symbols, constant-expression users, or unsupported addressing patterns. It returns `false` for the whole module if the first non-declaration function’s TTI says not to build relative tables.

Study notes: conversion inserts a new global `.rel` table of `i32` offsets and replaces `load (gep table, idx)` with `llvm.load.relative(table.rel, idx<<2)`. Original tables are erased afterward.

## `sources/llvm-project/llvm/lib/Transforms/Utils/SCCPSolver.cpp`
Purpose: implementation of the SCCP dataflow solver plus IR simplification helpers, tracking executable blocks/edges and value lattices for scalars, structs, globals, returns, and arguments.

Important symbols/configuration: `ValueLatticeElement` is the core abstract state; `SCCPInstVisitor` owns block worklists, instruction worklists, feasible-edge tracking, predicate info, tracked returns/globals, and invalidation. Notable helpers are `simplifyInstsInBlock()`, `removeNonFeasibleEdges()`, `inferReturnAttributes()`, `inferArgAttributes()`, `replaceSignedInst()`, `refineInstruction()`, and `simplifyInstruction()`. `MaxNumRangeExtensions` caps widening aggressiveness.

Dependencies/integration: ties together constant folding, `InstructionSimplify`, `ValueTracking`, `PredicateInfo`, target library info, and CFG mutation via `DomTreeUpdater`. It supports interprocedural tracking of returns and incoming arguments, specialization invalidation, and metadata-derived facts (`range`, `nonnull`, call attributes).

Risks: lattice invalidation after specialization is subtle; unknown/undef handling intentionally delays commitment and later resolves by marking leftover unknowns overdefined; struct tracking is partial and avoids nested-struct precision; call handling falls back aggressively unless callees are tracked or foldable. Temporary predicate SSA copies must be removed with `removeSSACopies()`.

Study notes: this file contains both the solver and post-solve canonicalization helpers. The executable-edge model is central: PHIs only consider feasible incoming edges, and `removeNonFeasibleEdges()` can structurally prune CFG afterward.

## `sources/llvm-project/llvm/lib/Transforms/Utils/SSAUpdater.cpp`
Purpose: generic helper for repairing SSA after unstructured rewrites, plus `LoadAndStorePromoter` for turning per-block load/store sets into SSA values.

Important symbols/configuration: `SSAUpdater` stores per-block available values in `AvailableValsTy`; `Initialize()`, `AddAvailableValue()`, `GetValueAtEndOfBlock()`, `GetValueInMiddleOfBlock()`, `RewriteUse()`, and `RewriteUseAfterInsertions()` are the main API. It reuses existing equivalent PHIs via `IsEquivalentPHI()` before creating new ones. `SSAUpdaterTraits` plugs into `SSAUpdaterImpl`.

Dependencies/integration: depends on CFG predecessor/successor iteration, PHI simplification, debug-value rewriting, and the templated `SSAUpdaterImpl`. `LoadAndStorePromoter::run()` groups uses by block, resolves intra-block ordering manually, then uses `SSAUpdater` for cross-block live-ins.

Risks: `GetValueInMiddleOfBlock()` assumes one logical SSA name and may create PHIs even in awkward CFGs; unreachable blocks get poison live-ins; duplicate-PHI search is local and bounded by structure rather than a deep global canonicalization. Debug updates only apply where block-local value availability is known.

Study notes: the split between intra-block reasoning and cross-block SSA construction is the key design point. `RewriteUseAfterInsertions()` differs from `RewriteUse()` by resolving non-PHI users at block end, which matters after new defs were inserted.
