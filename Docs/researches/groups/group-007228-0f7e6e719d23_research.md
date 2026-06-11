## `sources/llvm-project/llvm/unittests/Analysis/LoopInfoTest.cpp`
- Purpose: broad regression and behavior coverage for `llvm::LoopInfo`, especially loop metadata IDs, preorder traversal order, canonical loop bound extraction, guard detection, rotation status, auxiliary IV classification, exit-block queries, and LCSSA/token handling.
- Important symbols: `runWithLoopInfo`, `runWithLoopInfoPlus`, and `makeLLVMModule` are local harness helpers; most assertions target `Loop::getLoopID`, `setLoopID`, `getBounds(SE)`, `getInductionVariable(SE)`, `getLoopGuardBranch`, `isGuarded`, `isRotatedForm`, `isLoopSimplifyForm`, `isAuxiliaryInductionVariable`, `getUniqueExitBlocks`, `getUniqueNonLatchExitBlocks`, and `isLCSSAForm`.
- Dependencies/configuration: builds IR snippets with `parseAssemblyString`; analyses are constructed explicitly from `DominatorTree`, `LoopInfo`, `AssumptionCache`, `TargetLibraryInfo`, and `ScalarEvolution`. Tests use raw IR metadata like `!llvm.loop`, `!memprof`, and token-typed statepoint intrinsics where needed.
- Integration role: this file documents the contract between loop structure recovery and later analyses/passes that depend on normalized loop bounds, guard recognition, induction-variable discovery, and exit classification.
- Risks: many tests assume block order by incrementing `Function::iterator`; that is stable for parsed IR here but brittle if snippets are edited. Coverage is mostly happy-path/recognition logic; it does not exercise transformation passes that consume these results.
- Study notes: the guarded-loop cluster is especially useful for understanding which syntactic variants still canonicalize to the same `LoopBounds`; compare inverse guards/latches, `icmp ne`, unsigned predicates, decreasing loops, non-constant steps, multi-exit loops, and non-simplify-form failures.

## `sources/llvm-project/llvm/unittests/Analysis/LoopNestTest.cpp`
- Purpose: validates `LoopNestAnalysis` over perfect, imperfect, and instruction-intervened nests.
- Important symbols: `runTest`, `makeLLVMModule`, and `getInstructionByName`; main API under test is `LoopNest`, including `getOutermostLoop`, `getInnermostLoop`, `getLoops`, `getLoopsAtDepth`, `getLoopIndex`, `getLoop`, `getPerfectLoops`, `getNestDepth`, `getMaxPerfectDepth`, and `getInterveningInstructions`.
- Dependencies/configuration: relies on the same core analysis stack as loop tests: `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `AssumptionCache`, and `TargetLibraryInfo`.
- Integration role: captures how loop-nest analysis summarizes structural properties that later optimizations can use for tiling, interchange, fusion, or legality checks around perfect nesting.
- Risks: `dbgs()` output in `ImperfectLoopNest` is debug noise inside a unit test; ordering assertions for intervening instructions depend on exact IR layout and naming.
- Study notes: the third test is the clearest map of what counts as “intervening” code: header calls, preheader stores/calls, exit calls, and latch calls all contribute to breaking perfectness and are returned in a deterministic order.

## `sources/llvm-project/llvm/unittests/Analysis/MLModelRunnerTest.cpp`
- Purpose: tests the model-runner abstractions used by LLVM ML-driven heuristics: inert tensor storage, embedded/AOT inference, composed-model selection, and interactive FIFO-based inference.
- Important symbols: mock AOT model classes `MockAOTModelBase`, `AdditionAOTModel`, `DiffAOTModel`, `ComposedAOTModel`; helper `makeOptions()` sets `EmbeddedModelRunnerOptions::setFeedPrefix("prefix_")`. Test targets include `NoInferenceModelRunner`, `ReleaseModeModelRunner`, and `InteractiveModelRunner`.
- Dependencies/configuration: uses `TensorSpec` shape/type descriptions, LLVM diagnostics, MD5 hashing for `model_selector`, JSON protocol parsing, binary tensor IO over FIFOs, and `LLVM_ON_UNIX` gating for the interactive test.
- Integration role: this is effectively ABI-contract testing for generated model evaluators. It checks name-to-arg mapping, tensor layout stability, selector prepopulation, error surfacing through diagnostics, and the exact host/compiler exchange format for interactive mode.
- Risks: selector handling is intentionally strict and death-test based; failures depend on diagnostic wording. The interactive test is timing/order sensitive because both sides must open FIFOs in the right order and exchange raw bytes plus newline-delimited JSON.
- Study notes: `ComposedAOTModel` shows the expected multi-model embedding pattern: a selector tensor decides which submodel’s argument/result mapping is active, and the runner must initialize that selector before later tensor lookups.

## `sources/llvm-project/llvm/unittests/Analysis/MemoryBuiltinsTest.cpp`
- Purpose: a narrow semantic regression test for `MemoryBuiltins.h` around `allocsize` attributes.
- Important symbols: `isAllocLikeFn` and `isAllocationFn` are both expected to return false for a function that merely carries `allocsize`; the test constructs the callee and `CallInst` manually.
- Dependencies/configuration: uses only core IR building APIs plus `Attribute::getWithAllocSizeArgs`.
- Integration role: protects an important alias/optimization boundary: “pointer has sized storage” metadata must not automatically reclassify arbitrary functions as malloc-like allocation builtins.
- Risks: tiny coverage footprint; this only checks the negative case and leaves future positive generalization explicitly marked by the `FIXME`.
- Study notes: useful when auditing optimizer assumptions around custom allocators or annotated library functions.

## `sources/llvm-project/llvm/unittests/Analysis/MemoryProfileInfoTest.cpp`
- Purpose: extensive unit coverage for memprof metadata construction, trimming, simplification, and callstack traversal in both IR and summary-index forms.
- Important symbols: fixture helpers `makeLLVMModule`, `makeLLVMIndex`, `findCall`; core APIs include `hasSingleAllocType`, `buildCallstackMetadata`, `CallStackTrie::addCallStack`, `buildAndAttachMIBMetadata`, `getMIBAllocType`, `getMIBStackNode`, and `CallStack<...>` traversal helpers. Custom matcher `MemprofMetadataEquals` gives structural validation of `!memprof`.
- Dependencies/configuration: uses parsed IR and summary-index assembly, gmock matchers, `llvm::memprof` enums, and the global option `MemProfKeepAllNotColdContexts`.
- Integration role: these tests pin down how allocation-context profiling is serialized into call attributes vs `!memprof` metadata, how hot is downgraded to notcold for cloning decisions, and how trimming/pruning preserves only contexts needed by downstream cloning/hinting logic.
- Risks: global option mutation (`MemProfKeepAllNotColdContexts`) must be restored carefully; metadata ordering is asserted, so internal trie canonicalization changes can break tests even if semantics stay valid.
- Study notes: the most informative cases are `PruneUnneededNotColdContexts`, `KeepUnneededNotColdContexts`, and `ReTrimMIBContext`; together they show the reduction policy from raw context sets to the minimal ambiguity-preserving representation.

## `sources/llvm-project/llvm/unittests/Analysis/MemorySSATest.cpp`
- Purpose: large regression suite for `MemorySSA` and `MemorySSAUpdater`, covering incremental creation, removal, movement, CFG edge updates, walker cache correctness, alias-sensitive clobber queries, lifetime/invariant semantics, and debug-instruction exclusion.
- Important symbols: fixture `MemorySSATest` and nested `TestAnalyses` encapsulate `DominatorTree`, `AssumptionCache`, `AAResults`, `BasicAAResult`, `MemorySSA`, and `MemorySSAWalker`; most mutations flow through `MemorySSAUpdater` methods such as `createMemoryAccessInBB`, `insertDef`, `insertUse`, `removeMemoryAccess`, `moveBefore`, `moveAfter`, `moveToPlace`, and `applyInsertUpdates`.
- Dependencies/configuration: heavy use of `IRBuilder`, parsed IR, `BasicAA`, explicit `DataLayout`, CFG updates, and memory-location queries. Tests cover both synthetic IRBuilder CFGs and parsed IR for tricky loop/debug metadata cases.
- Integration role: this is core infrastructure validation for any optimization using MemorySSA-based dependence reasoning or maintaining MemorySSA incrementally after edits.
- Risks: many tests are highly structural and sensitive to precise block/instruction placement. Several cases intentionally exercise cache invalidation corner cases; failures may indicate subtle stale-optimization bugs rather than obvious SSA corruption.
- Study notes: key clusters are cache invalidation (`TestStoreDoubleQuery`, `MoveToBeforeLiveOnEntryInvalidatesCache`, `RemovingDefInvalidatesCache`), updater moves (`MoveAStore*`, `MoveAboveMemoryDef`, `TestVisitedBlocks`), and semantic clobber rules (`LifetimeMarkersAreClobbers`, `TestInvariantGroup`, `TestCallClobber`, `TestLoadClobber`).

## `sources/llvm-project/llvm/unittests/Analysis/PhiValuesTest.cpp`
- Purpose: tests `PhiValues` as a cached “reachable incoming concrete values” summary over direct and transitive PHI graphs.
- Important symbols: `PhiValues PV`, `PhiValues::ValueSet`, `getValuesForPhi`, and `invalidateValue`; the second test covers dependency propagation through PHI-of-PHI inputs.
- Dependencies/configuration: built entirely with manual IR construction; no analysis dependencies beyond core IR classes.
- Integration role: verifies that clients can cache PHI value sets but still recover correctness when uses are replaced, incoming edges are changed, or upstream PHIs are deleted.
- Risks: correctness relies on explicit invalidation by the caller; the tests demonstrate this contract rather than automatic tracking.
- Study notes: `DependentPhi` is the useful case for understanding invalidation granularity: changing `Phi1` must refresh `Phi3`, but unrelated `Phi2` state should remain stable until it becomes an incoming dependency.

## `sources/llvm-project/llvm/unittests/Analysis/PluginInlineAdvisorAnalysisTest.cpp`
- Purpose: tests plugin-based and programmatic customization of LLVM’s inline advisor.
- Important symbols: `libPath()` resolves the shared library next to the test binary; `FooOnlyInlineAdvisor` overrides `InlineAdvisor::getAdviceImpl`; `fooOnlyFactory` is wrapped by `PluginInlineAdvisorAnalysis`. `CompilerInstance` wires `PassBuilder`, analysis managers, and `ModuleInlinerPass`.
- Dependencies/configuration: depends on pass-plugin loading (`PassPlugin::Load`), `LLVM_PLUGIN_EXT`, `LLVM_ENABLE_PLUGINS`, call graph inspection, and the new pass manager setup/cross-registration sequence.
- Integration role: validates two extension mechanisms: dynamic plugins that should behave identically to the default advisor, and custom in-process advisor factories that alter inlining policy.
- Risks: plugin test depends on runtime shared-library discovery relative to the executable path; failures can be environmental rather than semantic. `FooOnlyInlineAdvisor` dereferences `CB.getCalledFunction()` directly, so the test corpus assumes direct calls only.
- Study notes: the custom-advisor test’s final invariant is simple but meaningful: after inlining, remaining call graph edges must never target `"foo"`, proving advisor decisions actually affected the inliner.

## `sources/llvm-project/llvm/unittests/Analysis/PluginInlineOrderAnalysisTest.cpp`
- Purpose: tests custom inline-order plugin loading rather than advisor policy.
- Important symbols: `libPath`, `CompilerInstance`, and the same pass-manager/inliner wiring as the advisor test; the loaded plugin is expected to alter candidate ordering so calls involving `"foo"` survive.
- Dependencies/configuration: requires plugin support (`LLVM_ENABLE_PLUGINS`) and runtime discovery of `InlineOrderPlugin` shared object.
- Integration role: covers the second inlining extension point, where the inliner’s worklist/order can be replaced without replacing the advisor itself.
- Risks: like the advisor plugin test, it is environment-sensitive. The assertion is indirect: it only checks that some call graph edge to `"foo"` remains, so it proves non-inlining of `"foo"` but not full ordering details.
- Study notes: compare this with the advisor test: same driver, different extension seam. It is useful for locating where LLVM separates “should inline?” from “which call should be considered next?”.

## `sources/llvm-project/llvm/unittests/Analysis/ProfileSummaryInfoTest.cpp`
- Purpose: validates `ProfileSummaryInfo` behavior for no-profile, instrumentation-profile, sample-profile, and partial-sample-profile cases, including percentile-based hot/cold classification and working-set heuristics.
- Important symbols: fixture helpers `buildPSI`, `buildBFI`, and `makeLLVMModule`; APIs under test include `hasProfileSummary`, `hasSampleProfile`, `hasInstrumentationProfile`, `hasPartialSampleProfile`, `isHotCount`, `isColdCount`, `is{Hot,Cold}Block`, `is{Hot,Cold}BlockNthPercentile`, `isHotCallSite`, `isFunctionEntryHot`, and `has{Large,Huge}WorkingSetSize`.
- Dependencies/configuration: constructs profile-summary metadata directly in IR module flags and branch weights, then derives `BranchProbabilityInfo`, `DominatorTree`, `LoopInfo`, and `BlockFrequencyInfo`. It mutates global option `ScalePartialSampleProfileWorkingSetSize`.
- Integration role: locks down how profile metadata feeds optimization heuristics at function, block, and callsite granularity, and how sample-profile partiality changes working-set interpretation.
- Risks: hand-built metadata strings are dense and easy to mis-edit. Tests with missing function entry counts explicitly document “return false” behavior, which downstream users must not misinterpret as “cold”.
- Study notes: `InstrProf` vs `SampleProf` shows a key semantic split: instrumented profiles ignore callsite `MD_prof` for hotness, while sample-profile hot callsites can be derived from attached metadata even when BFI alone is insufficient.

## `sources/llvm-project/llvm/unittests/Analysis/ReplaceWithVecLibTest.cpp`
- Purpose: debug-build-only regression test for `ReplaceWithVeclib`, specifically validating graceful handling of vector-function ABI mappings whose replacement signatures do or do not match the intrinsic being replaced.
- Important symbols: `parseIR`, fixture `ReplaceWithVecLibTest`, helper `run(const VecDesc&, const char *IR)`, and `VecDesc` mappings for `"llvm.powi.f32.i32"` to SVE-style `_ZGV..._powi` names.
- Dependencies/configuration: guarded by `#ifndef NDEBUG`; builds a `TargetLibraryInfoImpl` with custom vectorizable functions, registers `TargetLibraryAnalysis`, runs a `FunctionPassManager` with `ReplaceWithVeclib`, and captures stderr with `testing::internal::CaptureStderr()` while `llvm::DebugFlag` is enabled.
- Integration role: exercises the ABI/tooling boundary between TLI vector-function descriptors and actual IR intrinsic declarations. The pass must reject signature-mismatched mappings without crashing.
- Risks: assertions only run in debug builds, so release configurations skip this coverage entirely. Output matching is string-based and tied to current debug logging text.
- Study notes: the contrast between `_ZGVsMxvu` and `_ZGVsMxvv` is the core lesson: VFABI prefix encodes parameter ABI shape, and a mismatched prefix yields a type-index diagnostic instead of replacement.
