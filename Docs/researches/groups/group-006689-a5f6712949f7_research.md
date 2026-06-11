## `sources/llvm-project/llvm/lib/Transforms/Utils/Evaluator.cpp`
- Purpose: implements an LLVM IR interpreter-style constant evaluator used to execute simple, side-effect-constrained functions and blocks at compile time.
- Important symbols: `isSimpleEnoughValueToCommit*` filters storeable constants to backend-safe forms; `Evaluator::MutableValue`/`MutableAggregate` model mutable global memory snapshots; `ComputeLoadResult` resolves loads from mutated or initializer-backed globals; `EvaluateBlock` is the main instruction evaluator; `EvaluateFunction` executes whole functions with recursion/loop rejection.
- Dependencies/configuration: heavily relies on `DataLayout`, `ConstantFoldConstant`, `ConstantFoldInstOperands`, `ConstantFoldCall`, `ConstantFoldLoadFromConst`, plus IR classes for globals, intrinsics, branches, and aliases. `DEBUG_TYPE` is `evaluator`.
- Integration role: supports transforms needing semantic evaluation of LLVM IR without full codegen/runtime execution, tracking mutated globals, pseudo-allocas as temporary globals, call folding, and limited intrinsic handling.
- Risks/limits: rejects volatile ops, array allocas, varargs, interposable callees, unresolved function pointers, unsupported intrinsics/terminators, recursion, loops, large/non-noop `memset`, and complex stored constants. Pointer-cast stripping is tracked because return values derived that way may be unsafe to expose.
- Study notes: memory modeling is “initializer + mutation overlay” keyed by `GlobalVariable*`; control flow only succeeds for single-pass CFG traversal; PHIs are evaluated on block transitions; some intrinsics are ignored (`lifetime`, `assume`, `sideeffect`, `pseudoprobe`) while `invariant_start` populates `Invariants`.

## `sources/llvm-project/llvm/lib/Transforms/Utils/FixIrreducible.cpp`
- Purpose: converts irreducible SCCs in CFGs into natural loops by routing entries/backedges through newly created guard/header blocks.
- Important symbols: legacy `FixIrreducible` `FunctionPass`, new-PM `FixIrreduciblePass`, core helper `fixIrreducible`, loop repair helpers `updateLoopInfo` and `reconnectChildLoops`.
- Dependencies/configuration: uses `CycleAnalysis/CycleInfo`, `DominatorTree` via `DomTreeUpdater`, optional `LoopInfo`, and `ControlFlowHub`/`SplitCallBrEdge` from CFG utilities. `DEBUG_TYPE` is `fix-irreducible`.
- Integration role: normalizes problematic CFG structure so later loop- and dominator-based passes can reason about formerly irreducible control flow. Preserves/upgrades `CycleAnalysis`, `LoopAnalysis`, and `DominatorTreeAnalysis`.
- Risks/limits: explicitly cannot handle `switch` or `indirectbr`; `callbr` needs edge splitting shims; loop hierarchy maintenance is delicate, especially when an old cycle header was also a loop header and must be subsumed.
- Study notes: the transform redirects internal edges to the cycle header plus all external incoming edges, finalizes a `ControlFlowHub`, then mutates `CycleInfo`/`LoopInfo` to treat the first guard block as the new loop header.

## `sources/llvm-project/llvm/lib/Transforms/Utils/FlattenCFG.cpp`
- Purpose: performs local CFG flattening by combining chained/adjacent if-conditions and merging structurally identical if-regions.
- Important symbols: `FlattenCFGOpt`, `FlattenParallelAndOr` for parallel `and/or` branch synthesis, `MergeIfRegion` for collapsing repeated if-regions, `CompareIfRegionBlock` for legality/equivalence checks, and exported `llvm::FlattenCFG`.
- Dependencies/configuration: depends on `AliasAnalysis`, `ValueTracking::isSafeToSpeculativelyExecute`, `BasicBlockUtils`, `Local.h` helpers such as `GetIfCondition` and `InvertBranch`. `DEBUG_TYPE` is `flatten-cfg`.
- Integration role: simplifies control flow into fewer branches, enabling later simplification and canonicalization passes to see more direct boolean structure.
- Risks/limits: rejects PHIs, address-taken blocks, non-conditional predecessors, unsafe/speculation-hostile instructions, memory reads in compared blocks, and alias-uncertain memory writes. It mutates by splicing blocks and replacing discarded blocks with `unreachable`.
- Study notes: two separate patterns are recognized: chaining conditions into a parallel `or`/`and`, and merging sequential if-regions with identical bodies. Branch inversion is used to normalize mismatched then/else placement.

## `sources/llvm-project/llvm/lib/Transforms/Utils/FunctionComparator.cpp`
- Purpose: implements deterministic structural comparison of LLVM functions/constants/types for `MergeFunctions`-style equivalence and ordering decisions.
- Important symbols: comparison helpers (`cmpNumbers`, `cmpTypes`, `cmpConstants`, `cmpValues`, `cmpOperations`, `cmpBasicBlocks`, `compareSignature`, `compare`), plus metadata/attribute/inline-asm/GEP-specific comparators.
- Dependencies/configuration: uses `DataLayout`, rich IR type/value hierarchy, metadata classes, attributes, operand bundles, atomic ordering, and `GlobalNumberState` via `GlobalNumbers`. `DEBUG_TYPE` is `functioncomparator`.
- Integration role: provides a total-ish ordering/equality check across functions, walking CFGs from entry blocks and pairing corresponding SSA values by discovery order (`sn_mapL/R`).
- Risks/limits: metadata handling is intentionally incomplete in places (`cmpMetadata` notes non-constant/non-string metadata is effectively ignored); unreachable blocks are ignored because traversal is CFG-reachable only; some equivalence relies on deterministic module/host properties like raw constant-data byte order.
- Study notes: pointer types in addrspace 0 are normalized via `DataLayout::getIntPtrType`; GEPs prefer byte-offset comparison when possible; comparisons treat constants, metadata-as-values, inline asm, globals, and basic blocks through specialized logic before falling back to serial-number pairing.

## `sources/llvm-project/llvm/lib/Transforms/Utils/FunctionImportUtils.cpp`
- Purpose: performs ThinLTO-era global processing for imported/exported symbols, especially local promotion, linkage rewriting, dso_local handling, and COMDAT renaming.
- Important symbols/configuration: `FunctionImportGlobalProcessing`, CLI flags `use-source-filename-for-promoted-locals`, external `AlwaysRenamePromotedLocals`, and `thinlto-move-symbols`; core methods include `shouldPromoteLocalToGlobal`, `getPromotedName`, `getLinkage`, `processGlobalForThinLTO`, and `renameModuleForThinLTO`.
- Dependencies: `ModuleSummaryIndex`, `GlobalValueSummary`, `SetVector`, `collectUsedGlobalVariables`, `TimeTraceScope`, plus LLVM linkage/visibility/COMDAT APIs.
- Integration role: sits in the ThinLTO import/export pipeline, converting IRMover-linked modules into correct post-import linkage state and ensuring promoted locals become globally unique.
- Risks/limits: correctness depends on index availability and summary fidelity; source-filename-based promotion requires globally unique source filenames; non-renamable locals are guarded in debug builds; appending linkage and weak/linkonce-any imports are intentionally constrained.
- Study notes: imported definitions often become `available_externally`; promoted locals get hidden visibility plus renamed COMDAT leaders; write-only/read-only global summaries can trigger `"thinlto-internalize"` and even initializer nulling to suppress artificial reference promotion.

## `sources/llvm-project/llvm/lib/Transforms/Utils/GlobalStatus.cpp`
- Purpose: computes usage/status facts about a global-like value and decides whether constants are safely discardable.
- Important symbols: `strongerOrdering`, `isSafeToDestroyConstant`, recursive `analyzeGlobalAux`, and `GlobalStatus::analyzeGlobal`.
- Dependencies: IR `Use` graph traversal, `GlobalVariable`, load/store/atomic orderings, memory intrinsics, PHI/select/GEP/address-space-cast traversal, and thread-local intrinsic handling.
- Integration role: supports transforms that need to know whether a global is loaded, stored once, compared, accessed by multiple functions, or involved in ordering-sensitive operations.
- Risks/limits: analysis is conservative and bails on volatile ops, unknown instructions, non-callee call uses, unsafe constant users, thread-dependent stored constants, and address escapes. Recursive user traversal needs `VisitedUsers` to avoid PHI/select explosions.
- Study notes: `StoredType` is refined from initializer-equivalent stores through `StoredOnce` up to generic `Stored`; loads/stores strengthen `AtomicOrdering`; constant-expression pointers are recursively followed only when pointer-typed.

## `sources/llvm-project/llvm/lib/Transforms/Utils/GuardUtils.cpp`
- Purpose: utilities for turning implicit guards into explicit control flow and for manipulating widenable branches while preserving their recognizable pattern.
- Important symbols/configuration: CLI knob `guards-predicate-pass-branch-weight`; APIs `makeGuardControlFlowExplicit`, `widenWidenableBranch`, `setWidenableBranchCond`.
- Dependencies: `Analysis/GuardUtils` helpers such as `isWidenableBranch` and `parseWidenableBranch`, IR building utilities, `MDBuilder`, `SplitBlockAndInsertIfThen`, operand bundles, and guard/deopt intrinsics.
- Integration role: bridges guard intrinsics and regular CFG form, useful for passes that prefer explicit branches/deopt blocks but still need widenable-condition semantics.
- Risks/limits: correctness depends on preserving the branch shape expected by `parseWidenableBranch`; explicit-control-flow conversion rewrites metadata, successors, and return structure based on deopt intrinsic return type.
- Study notes: `makeGuardControlFlowExplicit` splits the block, swaps successors because the helper emits opposite polarity, propagates `make_implicit` metadata, installs branch weights, and optionally conjoins `experimental_widenable_condition` back into the branch.

## `sources/llvm-project/llvm/lib/Transforms/Utils/HelloWorld.cpp`
- Purpose: minimal example transformation/pass for the new pass manager.
- Important symbols: `HelloWorldPass::run`.
- Dependencies: only `Function` and `errs()`.
- Integration role: prints each function name and preserves all analyses; useful as scaffolding/example rather than optimization logic.
- Risks/limits: side effect is only diagnostic output; no transformation or filtering.
- Study notes: this is intentionally trivial and serves as a template for pass wiring.

## `sources/llvm-project/llvm/lib/Transforms/Utils/IRNormalizer.cpp`
- Purpose: normalizes IR for easier semantic diffing by renaming/reordering instructions and basic blocks without intended semantic change.
- Important symbols/configuration: `IRNormalizer` with `IRNormalizerOptions`; naming pipeline (`nameFunctionArguments`, `nameBasicBlocks`, `nameInstruction`, `foldInstructionName`); reordering pipeline (`reorderInstructions`, `reorderDefinition`, operand/PHI reordering); deterministic `hash_16_bytes`.
- Dependencies: `SetVector`, `SmallPtrSet`, `IRBuilder`, `InstIterator`, pass infrastructure, and instruction/classification APIs like `mayHaveSideEffects`, `isCommutative`, intrinsic IDs.
- Integration role: post-processes functions into a stable textual form so output from different pass pipelines can be compared more meaningfully.
- Risks/limits: only reorders within a basic block; skips sensitive constructs like musttail calls and certain convergence/deopt intrinsics; naming hashes are truncated substrings, so collisions are possible in principle though not handled here.
- Study notes: outputs are side-effecting or `ret` instructions; “initial” instructions are user-visible values with only immediate operands; output footprint hashing ties names to downstream effect sites; PHI incoming pairs are sorted by predecessor block name.

## `sources/llvm-project/llvm/lib/Transforms/Utils/InjectTLIMappings.cpp`
- Purpose: injects VFABI vector-function mapping attributes/declarations onto calls using `TargetLibraryInfo` vectorization knowledge.
- Important symbols/configuration: stats counters `NumCallInjected`, `NumVFDeclAdded`, `NumCompUsedAdded`; helpers `addVariantDeclaration`, `addMappingsFromTLI`, `runImpl`; pass `InjectTLIMappings`.
- Dependencies: `TargetLibraryInfo`, `VectorUtils`/`VFABI` demangling and attribute setters, `ModuleUtils::appendToCompilerUsed`, instruction iteration, and attribute compatibility filtering.
- Integration role: enriches scalar library calls with vector variants so vectorizers can discover target/library-provided vector entry points.
- Risks/limits: only handles direct `CallInst` calls to known functions and skips `nobuiltin` or bitcasted-function cases; varargs are unsupported; vector declarations must have incompatible return/arg attributes stripped.
- Study notes: for each vectorization factor up to TLI’s widest fixed/scalable VF, and for predicated/unpredicated variants, the pass adds missing mangled mapping strings and synthesizes external vector declarations pinned via `@llvm.compiler.used`.
