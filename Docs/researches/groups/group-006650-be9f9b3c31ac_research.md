## `sources/llvm-project/llvm/lib/Transforms/IPO/MergeFunctions.cpp`
Purpose: implements the IPO `mergefunc` pass that finds structurally equivalent LLVM IR functions, maintains them in a total order, and folds duplicates by deleting, aliasing, or thunking one function to another. The visible code covers pass entrypoints, eligibility filtering, function ordering, deferred reprocessing, direct-caller rewriting, thunk/alias creation, and the debug-info-preserving thunk path.

Important symbols/configuration:
- `MergeFunctionsPass::run`, `runOnModule`, `runOnFunctions`: public pass entrypoints for full-module and subset execution.
- `FunctionNode`: wraps `Function` plus `StructuralHash(*F)` for ordered-set insertion; `replaceBy` updates the in-tree representative after swaps.
- `MergeFunctions::FnTree` and `FNodesInTree`: core dedup state. `FnTree` uses `FunctionNodeCmp`, which first compares structural hash, then `FunctionComparator`.
- `Deferred`: weak-handle worklist for functions invalidated by RAUW/caller rewrites and re-analyzed in later sweeps.
- CLI/debug knobs:
  - `mergefunc-verify`: debug-only relation sanity check via `doFunctionalCheck`.
  - `mergefunc-preserve-debug-info`: keeps the original function as the thunk shell, preserving parameter-related debug records/instructions.
  - `mergefunc-use-aliases`: enables alias emission when legal.
- Stats: `NumFunctionsMerged`, `NumThunksWritten`, `NumAliasesWritten`, `NumDoubleWeak`.

Dependencies and integration:
- Heavy dependence on LLVM IR utilities: `StructuralHash`, `FunctionComparator`, `IRBuilder`, `GlobalAlias`, `ValueHandle`, debug metadata APIs, and `collectUsedGlobalVariables`.
- Integration with module symbol semantics is explicit:
  - `Used` tracks `llvm.used`/`llvm.compiler.used`, avoiding unsafe whole-function RAUW when symbol identity matters.
  - `copyMetadataIfPresent(..., "type"/"kcfi_type")` preserves CFI/KCFI-relevant metadata on synthesized thunk/internal functions.
  - `canCreateThunkFor` blocks varargs, kernel calling convention, and tiny functions.
- `DelToNewMap` exposes deleted-to-representative mappings for subset runs.

Behavioral notes:
- `run` prefilters by `StructuralHash`, only deferring functions whose hash collides with a neighbor after stable sort. Unique hashes are never compared further.
- `mergeTwoFunctions` has two main paths:
  - Interposable/ODR-sensitive case: creates a new shared implementation, then rewrites both originals as alias/thunk frontends.
  - Non-interposable case: prefers direct caller retargeting or whole-use replacement, and only emits a thunk/alias if needed.
- `isFuncOrderCorrect` defines the canonical survivor among equal functions: ODR before non-ODR, strong before weak/interposable, external before local, then lexical name order for deterministic cross-module behavior.
- `MergeFunctionsPDI` changes semantics materially: direct call sites to `G` are intentionally preserved for debugability, and only parameter-related debug records plus the new forwarding call/return remain in the thunk body.

Risks:
- Correctness depends on `FunctionComparator` inducing a true total order; the debug-only verifier checks symmetry/transitivity but is opt-in.
- `removeUsers` only strips functions containing instruction users before RAUW; non-instruction users are not reconsidered here, so correctness relies on surrounding LLVM invariants.
- Alias creation is intentionally restricted to `hasGlobalUnnamedAddr()` and supported linkage classes; enabling aliases changes symbol-level behavior and may interact with downstream tooling.
- Debug-info preservation path is invasive: it mutates the original CFG in place, deletes non-parameter entry-block state, and assumes the filtered records/instructions are sufficient for acceptable debug fidelity.
- The visible subset ends at `removeUsers`; study of full lifecycle should continue into any remaining helper logic below this excerpt if present.

Study notes:
- Read this file together with `FunctionComparator` and `StructuralHash` to understand the equivalence contract.
- Pay attention to the distinction between IR equivalence, symbol identity, and linkage/interposition legality; most complexity is in preserving those semantics while still folding code.
- The `MergeFunctionsPDI` path is effectively a separate transformation mode layered on top of the normal merge logic.

## `sources/llvm-project/llvm/lib/Transforms/IPO/ModuleInliner.cpp`
Purpose: implements module-wide inlining mechanics using a global priority worklist of call sites, rather than SCC/call-graph-local traversal. Profitability is delegated to `InlineAdvisor`; this file orchestrates discovery, scheduling, execution, and cleanup.

Important symbols/configuration:
- `ModuleInlinerPass::run`: main pass driver.
- `getAdvisor`: obtains an `InlineAdvisor` from `InlineAdvisorAnalysis`, or falls back to an owned `DefaultInlineAdvisor` for standalone/test usage.
- `CtxProfPromoteAlwaysInline`: hidden option enabling contextual-profile-guided indirect call promotion when specialized modules contain `alwaysinline` targets.
- Stats: `NumInlined`, `NumDeleted`.

Dependencies and integration:
- Analysis dependencies are broad and explicit:
  - `InlineAdvisorAnalysis`, `CtxProfAnalysis`, optional `ProfileSummaryAnalysis`.
  - Per-function analyses from `FAM`: `TargetLibraryInfo`, `OptimizationRemarkEmitter`, `AssumptionCache`, `BlockFrequencyAnalysis`, `AAManager`.
- Uses `getInlineOrder(...)` to obtain a module-global priority queue abstraction.
- Calls `InlineFunction(...)` with:
  - attribute merging enabled,
  - AA from the caller,
  - lifetime insertion,
  - inline history tracking,
  - contextual profile info.
- Integrates with optimization remarks: when a direct callee is declaration-only and not an intrinsic, it emits a missed-inline remark.

Behavioral notes:
- Initial worklist population scans every non-declaration function instruction-by-instruction:
  - direct calls to defined callees are queued immediately;
  - direct calls to declarations emit “unavailable definition” remarks;
  - indirect calls may be promoted first under contextual-profile mode.
- Main loop:
  - pops highest-priority `CallBase`,
  - asks the advisor for per-call advice,
  - attempts inlining only when recommended,
  - pushes newly exposed inlined call sites back onto the same global queue.
- Post-inline, it opportunistically tries devirtualization-style promotion on newly created indirect calls via `tryPromoteCall` when in a specialized contextual-profile module.
- Local callees with no remaining uses and not recognized as known library functions are eagerly tombstoned:
  - remove dead constant users,
  - erase pending queued calls whose caller is the dead callee,
  - `dropAllReferences`,
  - defer actual function deletion until the end.
- Final cleanup clears cached analyses for dead functions before erasing them from the module.

Risks:
- The file explicitly notes significant duplication with the SCC inliner, so behavioral drift between the two implementations is a maintenance risk.
- Priority-queue behavior depends on `InlineOrder`; determinism and profitability are partly external to this file.
- Dead-function deletion is intentionally deferred, so intermediate states contain body-less functions whose addresses remain valid; any misuse after `dropAllReferences()` would be a bug.
- `isKnownLibFunction` relies on `TargetLibraryInfo` and vector-library knowledge; misclassification could incorrectly delete a local helper that should remain callable through non-obvious means.
- Indirect call promotion is only partially integrated: one path is ctx-prof-specific during initial discovery, another is opportunistic after inlining, and a comment notes missing enablement for ctxprof in one branch.

Study notes:
- This file is the orchestration layer, not the cost model. For full understanding, pair it with `InlineAdvisor`, `InlineOrder`, and `InlineFunction`.
- The key design difference from SCC inlining is global scheduling: call sites compete module-wide instead of being constrained by bottom-up SCC traversal.
- The most important lifecycle to trace is: discover callsites -> advisor decision -> inline -> enqueue new sites -> eagerly mark trivially dead locals -> final deletion.
