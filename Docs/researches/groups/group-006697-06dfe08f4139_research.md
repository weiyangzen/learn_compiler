## `sources/llvm-project/llvm/lib/Transforms/Utils/SizeOpts.cpp`
Purpose: defines PGSO-related command-line toggles and the public `shouldOptimizeForSize` entry points for functions and basic blocks.

Important symbols/configuration:
- `EnablePGSO`, `PGSOLargeWorkingSetSizeOnly`, `PGSOColdCodeOnly`, and the PGO-mode-specific cold-code flags gate profile-guided size optimization behavior.
- `ForcePGSO`, `PgsoCutoffInstrProf`, `PgsoCutoffSampleProf` expose override/cutoff knobs.
- `BasicBlockBFIAdapter` is a thin adapter around `ProfileSummaryInfo` queries that require `BlockFrequencyInfo`.
- `shouldOptimizeForSize(const Function*)` and `shouldOptimizeForSize(const BasicBlock*)` fast-path `hasOptSize()` before delegating to shared impls declared elsewhere.

Dependencies:
- `ProfileSummaryInfo`-style APIs are used indirectly through the adapter.
- `BlockFrequencyInfo` is required for call-graph/block hotness and coldness queries.

Integration role:
- Shared utility layer for passes that need a uniform “optimize for size?” decision incorporating explicit `optsize` and profile data.

Risks:
- Behavior is heavily controlled by hidden global flags, so pipeline behavior can change silently via CLI.
- This file only wraps the real policy functions; understanding full behavior requires the corresponding impls in headers/other translation units.

Study notes:
- Start from the two exported `shouldOptimizeForSize` overloads.
- Treat `BasicBlockBFIAdapter` as plumbing for templated/shared logic rather than a policy source.

## `sources/llvm-project/llvm/lib/Transforms/Utils/SplitModule.cpp`
Purpose: splits one LLVM `Module` into `N` linkable partitions for parallel/LTO-oriented code generation.

Important symbols/configuration:
- `ClusterMapType`, `ComdatMembersType`, `ClusterIDMapType` track partitioning constraints.
- `addNonConstUser` and `addAllGlobalValueUsers` recursively union globals/functions that must stay together because of uses through instructions, globals, and constant-expression chains.
- `getGVPartitioningRoot` keeps aliases with aliasees and ifuncs with resolvers.
- `findPartitions` builds equivalence classes for locals/comdats/blockaddresses, then greedily balances clusters across `N` partitions using `BalancingQueueType`.
- `externalize` upgrades local linkage to hidden external linkage when `PreserveLocals` is false.
- `isInPartition` hashes symbol/comdat names with low 16 bits of MD5 for deterministic fallback partitioning.
- `SplitModule(...)` orchestrates optional externalization, local-preserving clustering, optional round-robin assignment of unmapped external functions, then `CloneModule` per partition.

Dependencies:
- IR graph types: `Function`, `GlobalVariable`, `GlobalAlias`, `GlobalIFunc`, `Comdat`, `BlockAddress`.
- Cloning/mapping infrastructure: `CloneModule`, `ValueToValueMapTy`.
- Deterministic hashing via `llvm::MD5`.

Integration role:
- Core utility for partitioned codegen where each cloned module contains selected definitions and declarations for the rest.

Risks:
- Determinism depends on name stabilization; unnamed entities are forcibly renamed to `"__llvmsplit_unnamed"`.
- Only locals/comdat/alias-ifunc relationships explicitly force clustering here; anything not captured falls back to hash/round-robin assignment.
- Clones all `N` partitions; comment notes the original module is not reused even for the last partition.

Study notes:
- Follow `recordGVSet` inside `findPartitions`; it encodes the “must stay together” rules.
- Distinguish two strategies: exact cluster preservation via `ClusterIDMap`, then name-hash fallback for everything else.

## `sources/llvm-project/llvm/lib/Transforms/Utils/SplitModuleByCategory.cpp`
Purpose: splits a module into multiple submodules based on caller-provided entry-point categories, pulling in each group’s transitive dependencies.

Important symbols/configuration:
- `EntryPointGroup` is a category id plus ordered `SetVector` of functions.
- `ModuleDesc` bundles a cloned module with its entry-point bookkeeping.
- `DependencyGraph` builds a reverse-style inclusion graph among `GlobalValue`s:
  - Any use by an instruction/global creates a dependency edge.
  - Indirect calls add edges from caller to all non-kernel functions of matching `FunctionType`.
- `collectFunctionsAndGlobalVariablesToExtract` seeds with entry points plus nondiscardable globals, then walks dependencies transitively.
- `extractSubModule` clones only requested definitions with `CloneModule`, then remaps entry-point pointers through `VMap`.
- `ModuleSplitter` iterates groups and emits one extracted submodule per group.
- `selectEntryPointGroups` uses `std::map<int, EntryPointSet>` for stable category ordering.

Dependencies:
- IR traversal utilities like `instructions(F)`.
- Cloning via `CloneModule`.
- Error-returning callback contract in `splitModuleTransitiveFromEntryPoints`.

Integration role:
- Higher-level, semantic module splitting API: category assignment is external, dependency closure is internal.

Risks:
- Indirect-call handling is conservative and can pull in every function with a matching signature.
- Dependency traversal treats constant-expression/global-variable use chains recursively; unusual user kinds hit `llvm_unreachable`.
- No deduplication across emitted modules; shared dependencies will be cloned into multiple outputs.

Study notes:
- The graph direction is “if node is present, these other globals must also be present.”
- Kernel calling convention is explicitly excluded from indirect-call candidate sets.

## `sources/llvm-project/llvm/lib/Transforms/Utils/StripConvergenceIntrinsics.cpp`
Purpose: removes convergence intrinsics and `convergencectrl` operand bundles once CFG-modifying passes no longer need them.

Important symbols/configuration:
- `stripConvergenceIntrinsics(Function&)` scans `CallInst`s, removes `LLVMContext::OB_convergencectrl` operand bundles, then deletes these intrinsic ids:
  - `experimental_convergence_entry`
  - `experimental_convergence_loop`
  - `experimental_convergence_anchor`
- `StripConvergenceIntrinsicsPass::run` is the new-PM wrapper preserving `CFGAnalyses`.
- `StripConvergenceIntrinsicsLegacyPass` plus `createStripConvergenceIntrinsicsPass()` provide legacy PM support.

Dependencies:
- `CallBase::removeOperandBundle`.
- `IntrinsicInst` / `Intrinsic` ids.
- Pass registration through `INITIALIZE_PASS`.

Integration role:
- Cleanup/normalization utility pass for IR after convergence-aware CFG work.

Risks:
- Metadata is copied when rebuilding calls, but semantic information in removed bundles/intrinsics is intentionally discarded.
- Only `CallInst` is handled explicitly in the stripping loop.

Study notes:
- The pass is CFG-preserving by design; all changes are local call/intrinsic rewrites.
- Deferred deletion of intrinsics avoids token-use ordering issues.

## `sources/llvm-project/llvm/lib/Transforms/Utils/StripGCRelocates.cpp`
Purpose: strips `gc.relocate` intrinsics produced by statepoint rewriting, mainly for analysis/debugging workflows that want simpler IR.

Important symbols/configuration:
- `stripGCRelocates(Function&)` collects `GCRelocateInst`s whose token operand is a `GCStatepointInst`.
- Replacement value is `getDerivedPtr()`, optionally wrapped in a `BitCastInst` to match the relocate’s type.
- `StripGCRelocates::run` preserves only `CFGAnalyses`.

Dependencies:
- GC/statepoint IR classes from `llvm/IR/Statepoint.h`.
- Instruction iteration via `instructions(F)`.

Integration role:
- Utility transformation that intentionally produces semantically incorrect GC IR but simpler IR structure for consumers that do not care about relocation semantics.

Risks:
- File comments explicitly state resulting IR is incorrect for execution.
- Landing-pad-related relocates are not handled.
- Can introduce extra bitcasts that rely on later cleanup (`instcombine` mentioned in comment).

Study notes:
- This is not a correctness-preserving optimization pass; it is a tooling/inspection aid.
- The pass preserves CFG but invalidates most semantic analyses.

## `sources/llvm-project/llvm/lib/Transforms/Utils/StripNonLineTableDebugInfo.cpp`
Purpose: pass wrapper that strips debug info except line-table information.

Important symbols/configuration:
- `StripNonLineTableDebugInfoPass::run(Module&, ModuleAnalysisManager&)` calls `llvm::stripNonLineTableDebugInfo(M)` and preserves `CFGAnalyses`.

Dependencies:
- `llvm/IR/DebugInfo.h` for the underlying strip helper.

Integration role:
- Thin new-PM adapter around an existing module-level debug-info utility.

Risks:
- No local policy here; behavior is entirely delegated to the helper.
- Return value does not differentiate “changed” vs “unchanged”; it always preserves CFG analyses after calling the helper.

Study notes:
- This file is mostly pass wiring, not the stripping implementation itself.

## `sources/llvm-project/llvm/lib/Transforms/Utils/SymbolRewriter.cpp`
Purpose: implements a symbol-renaming pass driven by YAML map files, supporting functions, globals, and aliases.

Important symbols/configuration:
- Hidden CLI list `RewriteMapFiles("rewrite-map-file", ...)` supplies YAML inputs.
- `rewriteComdat` keeps comdat names synchronized with renamed `GlobalObject`s.
- `ExplicitRewriteDescriptor` rewrites one exact symbol from `Source` to `Target`; optional `Naked` prefixes function names with `\01`.
- `PatternRewriteDescriptor` applies regex substitution over all symbols of a kind.
- Type aliases define concrete descriptor classes for functions, globals, and named aliases.
- `RewriteMapParser`:
  - loads buffers from files,
  - parses YAML documents as mappings,
  - dispatches by top-level keys `"function"`, `"global variable"`, `"global alias"`,
  - validates that exactly one of `target` or `transform` is present,
  - validates regex syntax for pattern-based rewrites.
- `RewriteSymbolPass::runImpl` applies all descriptors; `loadAndParseMapFiles` populates them from CLI files.

Dependencies:
- YAML streaming parser APIs.
- `Regex` substitution.
- Module symbol lookup methods (`getFunction`, `getGlobalVariable`, `getNamedAlias`).

Integration role:
- Compiler pass for mass symbol rewriting without manually editing IR/module text.

Risks:
- `report_fatal_error` is used for unreadable files, invalid transforms, and parse failures; bad input is fatal.
- Pattern rewrites iterate live module symbol lists and may collide with existing names; code resolves this by adopting existing `ValueName`s when target already exists.
- Comments document a YAML grammar, but parser is case-sensitive on keys like `"source"`, `"target"`, `"transform"`, `"naked"`.

Study notes:
- Separate “descriptor definition” from “parser”; the parser only builds rewrite actions, and `performOnModule` executes them.
- Comdat rewriting matters for ABI/linkage correctness when renaming global objects.

## `sources/llvm-project/llvm/lib/Transforms/Utils/UnifyFunctionExitNodes.cpp`
Purpose: forces a function to have at most one `return` block and one `unreachable` block.

Important symbols/configuration:
- `unifyUnreachableBlocks` collects blocks ending in `UnreachableInst`, creates `UnifiedUnreachableBlock`, replaces original terminators with branches to it.
- `unifyReturnBlocks` collects blocks ending in `ReturnInst`, creates `UnifiedReturnBlock`, optionally inserts a `PHINode` named `UnifiedRetVal`, and branches all old return blocks to the new one.
- `UnifyFunctionExitNodesPass::run` returns `PreservedAnalyses::all()` only if nothing changed.

Dependencies:
- Basic IR construction: `BasicBlock::Create`, `ReturnInst::Create`, `UncondBrInst::Create`, `PHINode::Create`.

Integration role:
- Structural CFG normalization useful for later passes that prefer single-exit functions.

Risks:
- No analysis preservation beyond the default empty `PreservedAnalyses` when changed.
- Rewrites terminators directly; any pass relying on original exit-block identities must run before this.

Study notes:
- The pass treats return and unreachable exits independently; a function can end up with both a unified return block and a unified unreachable block.

## `sources/llvm-project/llvm/lib/Transforms/Utils/UnifyLoopExits.cpp`
Purpose: rewrites natural loops so each loop exits through one synthesized block.

Important symbols/configuration:
- Hidden CLI `MaxBooleansInControlFlowHub` caps how many outgoing blocks a boolean-encoded `ControlFlowHub` may represent.
- Legacy and new-PM pass wrappers preserve `LoopInfo` and `DominatorTree` when successful.
- `restoreSSA` repairs dominance after exit merging by inserting PHIs in the unified exit for defs inside the loop used outside it; missing incoming defs become `PoisonValue`.
- `unifyLoopExits`:
  - collects exiting blocks,
  - uses `ControlFlowHub` to redirect exits,
  - special-cases `CallBrInst` by splitting edges with `SplitCallBrEdge`,
  - restores SSA,
  - updates/verifies DT/LI,
  - adds guard blocks and certain split `callbr` targets to the parent loop.
- `runImpl` processes loops in preorder.

Dependencies:
- `LoopInfo`, `DominatorTree`, `DomTreeUpdater`.
- `ControlFlowHub` and `BasicBlockUtils`.
- Debug-only verification hooks.

Integration role:
- CFG normalization for loop optimizations that benefit from single-exit loop structure.

Risks:
- Hard assertion for unsupported terminators other than unconditional/conditional branch and `callbr`.
- SSA repair uses poison on newly reachable paths; correct but can expose poison-sensitive downstream behavior.
- Loop membership repair depends on parent-loop handling for newly created blocks.

Study notes:
- The key subtlety is not the hub creation but post-transform SSA restoration.
- `ExitingBlocks` is reused later for PHI incoming blocks, which is why `callbr` handling rewrites entries in that vector.

## `sources/llvm-project/llvm/lib/Transforms/Utils/Utils.cpp`
Purpose: central initialization hook for passes in the `TransformUtils` library.

Important symbols/configuration:
- `initializeTransformUtils(PassRegistry&)` registers a specific set of legacy passes, including:
  - `BreakCriticalEdges`
  - `CanonicalizeFreezeInLoops`
  - `LCSSAWrapperPass`
  - `LoopSimplify`
  - lowering/promote passes
  - `FixIrreducible`
  - `UnifyLoopExitsLegacyPass`

Dependencies:
- Pass registry/init APIs from `InitializePasses.h` and `PassRegistry.h`.

Integration role:
- Library-level registration entry point for legacy pass infrastructure.

Risks:
- Only passes explicitly listed here are initialized.
- This file says nothing about new-PM registration.

Study notes:
- Useful mainly when tracing legacy pass availability/link-time initialization.

## `sources/llvm-project/llvm/lib/Transforms/Utils/VNCoercion.cpp`
Purpose: value-numbering utility code for forwarding stored/clobbering values into loads of possibly different types.

Important symbols/configuration:
- `isFirstClassAggregateOrScalableType` blocks unsupported coercions for structs/arrays/scalable types in many paths.
- `canCoerceMustAliasedValueToLoad` is the central legality filter:
  - checks size relationships via `DataLayout`,
  - supports scalable-to-fixed vector extract in a narrow case,
  - rejects aggregate/target-extension types,
  - handles non-integral pointers carefully, with a null-value memset exception.
- `coerceAvailableValueToLoadType` materializes the coerced value using bitcasts, ptr-int casts, shifts/truncs, and `llvm.vector.extract`.
- `analyzeLoadFromClobberingWrite` computes byte offsets when the load is fully covered by a store/load/mem intrinsic to the same base object.
- `analyzeLoadFromClobberingStore`, `...Load`, `...MemInst` wrap the generic analysis for specific producer kinds.
- `getValueForLoad`, `getConstantValueForLoad`, `getMemInstValueForLoad`, `getConstantMemInstValueForLoad` synthesize forwarded runtime or constant values.

Dependencies:
- `DataLayout`, `IRBuilder`, `ConstantFold*` helpers.
- Value-tracking helpers such as `GetPointerBaseWithConstantOffset`, `getUnderlyingObject`.
- Memory intrinsic classes.

Integration role:
- Shared support logic for GVN/memdep-style optimizations that replace loads with known available values.

Risks:
- Heavy dependence on exact type-size and endianness rules.
- Scalable vector support is partial and carefully special-cased.
- Non-integral pointer rules are restrictive; mishandling would be semantically wrong, so many cases intentionally bail out.

Study notes:
- Separate the problem into two phases: “is forwarding legal?” (`canCoerce...`) and “how do we build the forwarded value?” (`coerceAvailableValueToLoadType` / `getValueForLoad`).
- The memintrinsic constant-global path is a notable constant-folding fast path.

## `sources/llvm-project/llvm/lib/Transforms/Utils/ValueMapper.cpp`
Purpose: core implementation of LLVM value/metadata remapping used by cloning, linking, importing, and other IR transformation utilities.

Important symbols/configuration:
- `Mapper` is the main engine behind the public `ValueMapper` wrapper.
- `MappingContext` supports alternate `ValueToValueMapTy` plus optional `ValueMaterializer`; scheduled work items carry an `MCID`.
- Worklist machinery (`WorklistEntry`, `flush`) defers remapping of:
  - global initializers,
  - appending globals,
  - aliases/ifuncs,
  - whole functions.
- `mapValue` handles:
  - seeded mappings,
  - materialization,
  - identity mapping for globals,
  - inline asm with optional type remap,
  - `MetadataAsValue` / `LocalAsMetadata` / `DIArgList`,
  - special constants like `BlockAddress`, `DSOLocalEquivalent`, `NoCFIValue`,
  - recursively rebuilt constants with optional type remapping.
- `DelayedBasicBlock` supports `BlockAddress` mapping before function bodies are materialized.
- Metadata remapping is split between `Mapper` and `MDNodeMapper`.
  - Distinct nodes may be reused or cloned depending on flags.
  - Uniqued nodes are remapped through a post-order graph algorithm with change propagation and cycle resolution.
- `remapInstruction`, `remapFunction`, `remapDbgRecord`, `remapGlobalObjectMetadata` update operands, PHIs, metadata, debug records, function types, typed attributes, and source atoms.
- Public `ValueMapper` methods are mostly thin wrappers around a `FlushingMapper` RAII helper.

Dependencies:
- Broad IR surface area: values, constants, metadata/debug metadata, instructions, globals, aliases, ifuncs.
- Remap flags and helper interfaces from `ValueMapper.h`.
- `TrackingMDRef`, `TempMDNode`, `MDNode::replaceWithUniqued/distinct`.

Integration role:
- Shared low-level remapping substrate for many TransformUtils facilities, especially cloning and IR motion across modules/functions.

Risks:
- Semantics depend strongly on `RemapFlags`; e.g. missing locals, module-level identity mapping, metadata reuse.
- Metadata mapping is subtle because uniqued/distinct nodes and cycles are handled differently.
- Deferred work must be flushed; destructor asserts no pending work.
- `ConstantAsMetadata` is intentionally not memoized due to lifetime issues.

Study notes:
- Read in layers: public `ValueMapper` API, then `Mapper::mapValue`, then metadata-specific `MDNodeMapper`.
- `flush()` is critical; many mappings are intentionally incomplete until deferred global/function work runs.
- The file mixes value remapping, metadata graph rewriting, and debug-info repair; treat them as separate subsystems.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/CMakeLists.txt`
Purpose: declares the `LLVMVectorize` component library and its source/layout dependencies.

Important symbols/configuration:
- `add_llvm_component_library(LLVMVectorize ...)` lists vectorization sources, including classic passes (`LoopVectorize.cpp`, `SLPVectorizer.cpp`, `LoadStoreVectorizer.cpp`) and the `SandboxVectorizer/*` subtree.
- `ADDITIONAL_HEADER_DIRS` points at `llvm/Transforms`, `llvm/Transforms/Vectorize`, and `.../SandboxVectorizer`.
- `DEPENDS intrinsics_gen` means generated intrinsic headers/tables are required before building this component.
- `LINK_COMPONENTS` pulls in `Analysis`, `Core`, `Support`, `TransformUtils`, and `SandboxIR`.

Dependencies:
- Build-system level dependency on LLVM component library infrastructure and generated intrinsics.

Integration role:
- Build manifest tying vectorization implementations into one linkable LLVM component.

Risks:
- Library membership is explicit; adding/removing vectorizer source files requires updating this list.
- `SandboxVectorizer` code is first-class in the component build, not optional in this manifest.

Study notes:
- Useful for scoping what belongs to the vectorization library and what it links against.

## `sources/llvm-project/llvm/lib/Transforms/Vectorize/LoadStoreVectorizer.cpp`
Purpose: late GPU-oriented pass that merges chains of scalar loads/stores on sequential addresses into vector loads/stores, with masked/gap-filled variants when profitable/legal.

Important symbols/configuration:
- Pass-level statistics: `NumVectorInstructions`, `NumScalarsVectorized`.
- `EqClassKey` groups accesses by underlying object, address space, scalar element width, and load/store kind.
- `ChainElem` / `Chain` represent accesses with known constant offsets from a leader; helpers sort by BB order or offset order.
- `Vectorizer` owns pass state (`AA`, `AC`, `DT`, `SE`, `TTI`, `DL`, `IRBuilder`, erasure tracking, extra synthesized elements).
- `run` partitions BBs into “pseudo-BBs” separated by instructions not guaranteed to transfer control to successors.
- `collectEquivalenceClasses` filters legal/simple load-store candidates and groups them.
- `mergeEquivalenceClasses` can merge groups whose underlying objects differ by one indirection level.
- `gatherChains` finds constant-offset chains using SCEV-backed offset discovery with MRU throttling (`MaxChainsToTry = 64`) to limit quadratic behavior.
- `splitChainByMayAliasInstrs`, `splitChainByContiguity`, `splitChainByAlignment` progressively refine chains to safe/legal vectorizable segments.
- `vectorizeChain` builds aligned or masked vector loads/stores, extracts/inserts scalar pieces, propagates metadata, and schedules old scalars for deletion.
- Gap handling:
  - `createExtraElementAfter` synthesizes extra loads/stores/GEPs.
  - `createMaskForExtraElements` produces constant masks so extra elements can be masked off.
  - `deleteExtraElements` cleans up unused synthetic operations.
- Offset analysis:
  - `getConstantOffset`, `getConstantOffsetComplexAddrs`, `getConstantOffsetSelects` use constant-offset stripping, SCEV, nowrap-pattern matching, known-bits reasoning, and limited select recursion (`MaxDepth = 3`).

Dependencies:
- Analyses: `AliasAnalysis`, `AssumptionCache`, `ScalarEvolution`, `DominatorTree`, `TargetTransformInfo`.
- IR utilities: `getUnderlyingObject`, `RecursivelyDeleteTriviallyDeadInstructions`, masked load/store builder APIs.
- Legacy and new pass managers are both supported.

Integration role:
- Specialized vectorizer for memory-access coalescing, especially effective on GPU targets where vector loads map well to scalar-register hardware behavior.

Risks:
- Heuristic-heavy: profitability/legality depends on TTI answers, alignment, register width, masked-load/store support, and several conservative gap-fill rules.
- The pass mutates IR aggressively and temporarily introduces synthetic loads/stores and GEPs that must be cleaned up correctly.
- Many paths assume power-of-two scalar element sizes and simple direct-branch CFG regions.
- Alias safety is local to pseudo-BBs and uses motion checks rather than full scheduling.

Study notes:
- Best way to read it is pipeline order: `run` -> `collectEquivalenceClasses` -> `gatherChains` -> split phases -> `vectorizeChain`.
- Distinguish two separate “artificial extension” mechanisms:
  - fill gaps in contiguous memory,
  - extend short non-power-of-two chains to legal masked vector widths.
- The core target contract lives in TTI queries: legality and speed drive most filtering.
