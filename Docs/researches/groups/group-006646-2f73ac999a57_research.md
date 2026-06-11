## `sources/llvm-project/llvm/lib/Transforms/IPO/FunctionImport.cpp`
Purpose: ThinLTO summary-driven cross-module import engine. It decides what functions, globals, and optional declarations to import, computes import/export sets across modules, updates dead/live summary state, and performs backend IR moving/linking.

Important symbols/configuration:
- `cl::opt` flags control policy and testing behavior: `ImportInstrLimit`, `ImportCutoff`, `ImportInstrFactor`, hot/cold/critical multipliers, `ImportDeclaration`, `WorkloadDefinitions`, `UseCtxProfile`, `CtxprofMoveRootsToOwnModule`, `EnableImportMetadata`, `ForceImportAll`.
- `FunctionImporter::ImportMapTy` stores `(source module, GUID, import kind)` with definition-over-declaration precedence.
- `selectCallee` and `qualifyCalleeCandidates` encode import legality and threshold-based selection; rejection reasons are tracked via `ImportFailureReason`.
- `GlobalsImporter` recursively imports referenced global vars when legal, including declaration fallback when `ImportDeclaration` is enabled.
- `ModuleImportsManager` is the main planner; `WorkloadImportsManager` overrides policy using JSON workload definitions or contextual profile roots.
- `ComputeCrossModuleImport`, `gatherImportedSummariesForModule`, `EmitImportsFiles`, and `processImportsFiles` support thin link planning and backend index materialization.
- `computeDeadSymbolsAndUpdateIndirectCalls` / `computeDeadSymbolsWithConstProp` mark live summaries, update indirect call GUIDs, and propagate attributes.
- `thinLTOFinalizeInModule` and `thinLTOInternalizeModule` apply summary-derived linkage/visibility/internalization after import.
- `FunctionImporter::importFunctions` lazily loads source modules, materializes selected globals, rewrites aliases as cloned aliasees, renames via `renameModuleForThinLTO`, and uses `IRMover` to link imports.

Dependencies:
- Heavy coupling to `ModuleSummaryIndex`, `FunctionSummary`, `GlobalVarSummary`, `ValueInfo`, `IRMover`, `renameModuleForThinLTO`, `internalizeModule`, `CloneFunction`, `PGOCtxProfileReader`, JSON parsing, and lazy bitcode/IR loading.
- Uses liveness, prevailing-copy, linkage, and profile hotness information from earlier ThinLTO analysis.

Integration role:
- Central IPO/ThinLTO bridge between summary analysis and backend module mutation.
- Thin link computes import/export plans; backend uses those plans to load modules and splice selected IR while preserving linkage semantics and summary consistency.

Risks:
- Many policy branches are flag-driven and test-only paths (`ImportAllIndex`, `ImportDeclaration`, workload JSON) can diverge from production assumptions.
- Local-linkage collision handling depends on module-path uniqueness and PGO naming conventions.
- Alias import is simplified by cloning aliasees; non-function or complex alias cases are intentionally limited.
- Dead-symbol and prevailing-copy logic is correctness-sensitive; mistakes can cause undefined references, missed internalization, or over-importing.
- Static `ImportCount` inside `computeImportForFunction` is process-global state, not obviously per-module scoped.

Study notes:
- Read in four passes: candidate qualification/selection, module-level planning, backend import execution, post-import finalization/internalization.
- The workload-aware manager is a separate policy layer; core import legality still comes from the same candidate filters.
- Debug/stat counters are extensive and useful for tracing import decisions and regressions.

## `sources/llvm-project/llvm/lib/Transforms/IPO/FunctionSpecialization.cpp`
Purpose: IPO pass that clones functions for constant actual arguments so SCCP/constant folding can propagate across call boundaries, reduce code/latency, and sometimes expose indirect-call inlining.

Important symbols/configuration:
- `cl::opt` knobs gate aggressiveness: `ForceSpecialization`, `MaxClones`, PHI/discovery limits, `MinFunctionSize`, code-size/latency/inlining thresholds, `SpecializeOnAddress`, `SpecializeLiteralConstant`.
- `InstCostVisitor` estimates specialization benefit by tracking known constants, folding instructions, estimating dead basic blocks from `switch`/`br`, and computing code-size plus latency savings.
- `findSpecializations` builds `SpecSig` candidates from constant call operands, deduplicates them, and computes profitability.
- `createSpecialization` clones a candidate, forces internal linkage, seeds `SCCPSolver` with specialized args, and tracks the clone.
- `updateCallSites` retargets matching calls to best clones and marks originals dead when fully specialized and not address-taken.
- `promoteConstantStackValues` turns promotable stack-stored constants into internal globals to unlock recursive/multi-iteration specialization.
- `removeSSACopy`/`cleanUpSSA` strip SCCP-inserted bitcasts that would otherwise block later analysis.

Dependencies:
- Relies on `SCCPSolver`, `CodeMetrics`, `TargetTransformInfo`, `InlineCost`, `ConstantFold*`, `InstructionSimplify`, `BlockFrequencyInfo`, and function/profile metadata.
- Profitability mixes SCCP-derived lattice info with TTI code-size/latency costs and inline heuristics.

Integration role:
- Sits after or alongside IPSCCP-style analysis, using solver executability/lattice state to find constant arguments and then reruns solver after cloning/callsite rewrites.
- Feeds downstream simplification by creating internally linked clones with constant formal parameters.

Risks:
- Heuristics are highly tunable; bad thresholds can cause code-size blowup or missed profitable clones.
- Recursive handling depends on stack-value promotion and repeated solver passes; this is subtle and could miss opportunities or create extra globals.
- `updateCallSites` picks the highest-score matching specialization, so overlapping signatures rely on score ordering rather than a more explicit dominance rule.
- Address-based specialization is intentionally restricted because specializing on mutable global addresses is unsafe unless opt-in.

Study notes:
- The pass is mostly “candidate discovery + cost model + clone/retarget + SCCP rerun.”
- `InstCostVisitor` is the hardest part: it approximates what constant propagation will delete before actually cloning.
- Good entry points for tracing are `run()`, `findSpecializations()`, `createSpecialization()`, and `updateCallSites()`.

## `sources/llvm-project/llvm/lib/Transforms/IPO/GlobalDCE.cpp`
Purpose: Aggressive module-level dead global elimination. It computes a liveness graph over functions, globals, aliases, and ifuncs, propagates from obviously live roots, then removes everything unreachable. It also supports virtual function elimination when vtable/type metadata is precise enough.

Important symbols/configuration:
- `GlobalDCELegacyPass` wraps `GlobalDCEPass` for the legacy PM.
- `ClEnableVFE` enables virtual function elimination support.
- `ComputeDependencies` walks from constants/instructions/users to owning `GlobalValue`s, caching constant-expression dependency expansion.
- `UpdateGVDependencies` builds reverse dependency edges in `GVDependencies`.
- `MarkLive` marks a global alive and recursively marks same-COMDAT members alive.
- `ScanVTables`, `ScanTypeCheckedLoadIntrinsics`, `ScanVTableLoad`, and `AddVirtualFunctionDependencies` derive vtable-to-virtual-function reachability using `type` metadata and `llvm.type.checked.load*` intrinsics.
- `run()` removes empty global ctors, seeds liveness from non-discardable definitions, propagates reachability, then clears initializers/bodies/aliasees/resolvers before erasing dead globals.

Dependencies:
- Uses IR metadata (`MD_type`, module flags), ctor utilities, `TypeMetadataUtils` helpers like `getPointerAtOffset`, `replaceRelativePointerUsersWithZero`, and `GlobalStatus`/linkage queries.
- COMDAT handling is important: liveness is group-based, not per-member only.

Integration role:
- Late IPO cleanup pass that shrinks IR after other IPO/linkage transformations.
- VFE integration lets type metadata and devirtualization-related intrinsics refine dependency precision beyond plain initializer/use scanning.

Risks:
- VFE is only safe when metadata and checked-load coverage are complete; the pass explicitly disables or degrades precision when that guarantee is weak.
- Dependency discovery is user-based and conservative around constants; odd IR patterns may keep things alive.
- Dead virtual functions may still be referenced by vtables, so the pass nulls or zeroes users before erasure; relative-pointer handling is especially ABI-sensitive.
- COMDAT semantics must remain consistent; partial deletion would be incorrect.

Study notes:
- The algorithm is straightforward once viewed as reverse reachability: compute “who keeps whom alive,” then flood from obvious roots.
- The vtable/type-metadata path is the most specialized logic; the rest is generic global reachability plus staged teardown.
- `Changed` is driven only by actual erasure/ctor cleanup, not just dependency analysis.
