## `sources/llvm-project/llvm/unittests/Analysis/IRSimilarityIdentifierTest.cpp`
Purpose: exhaustive unit coverage for `IRSimilarityIdentifier`, `IRInstructionMapper`, and `IRSimilarityCandidate`, using inline LLVM IR snippets to validate instruction canonicalization, legality filtering, structural matching, and end-to-end similarity discovery.

Important symbols/configuration:
- `makeLLVMModule`, `getVectors`, `getSimilarities`: test helpers for IR parsing, mapper output extraction, and similarity search.
- `IRInstructionMapper` is exercised across opcode/type/predicate/call/memory-op dimensions.
- `Mapper.InstClassifier` toggles behavior for branches, indirect calls, and intrinsics.
- `longSimCandCompare` builds `IRSimilarityCandidate` ranges and checks either `isSimilar` or `compareStructure`.

Dependencies:
- `llvm/Analysis/IRSimilarityIdentifier.h` is the core API under test.
- `parseAssemblyString`, `LLVMContext`, `Module` provide synthetic IR input.
- `SpecificBumpPtrAllocator<IRInstructionData>` and `IRInstructionDataList` matter because mapper lifetime/storage is allocator-backed.
- `gtest` drives assertions.

Integration role:
- Encodes the contract for how LLVM IR is reduced into unsigned signatures and later grouped into structurally similar regions.
- Covers edge cases relevant to IR outlining/similarity consumers: commutativity, predicate isomorphism, debug records, PHIs/branches, intrinsics, EH ops, varargs, and call matching by name/signature.

Risks:
- Heavily value-by-position based (`UnsignedVec[i]`, fixed candidate start indices), so internal mapper ordering changes can break many tests.
- Large surface area makes this file a de facto spec; behavior changes in legality policy or canonicalization must update many expectations.
- Some comments are slightly imprecise (“same volatile settings are mapped to different unsigned integers” while asserting equality), so assertions are more reliable than prose.

Study notes:
- Legal instructions appear to get compact comparable IDs; illegal instructions are assigned large descending IDs above `Mapper.IllegalInstrNumber`.
- Similarity is tested in two layers: instruction-level equivalence and structure-level operand/cfg relation matching.
- Branch/PHI structure tests are especially useful for understanding region-relative control-flow matching rules.

## `sources/llvm-project/llvm/unittests/Analysis/IVDescriptorsTest.cpp`
Purpose: validates induction and reduction recognition in `IVDescriptors`, especially `InductionDescriptor::isInductionPHI` and `RecurrenceDescriptor::isReductionPHI`.

Important symbols/configuration:
- `runWithLoopInfoAndSE` constructs `TargetLibraryInfo`, `AssumptionCache`, `DominatorTree`, `LoopInfo`, and `ScalarEvolution` before invoking a callback.
- `parseIR` centralizes assembly parsing with error printing.
- Tests cover integer induction with a single latch, pointer-to-int corner cases, FP min/max reductions, unsupported “find last” style PHIs, and reduction detection without passing SCEV.

Dependencies:
- Analysis stack: `LoopInfo`, `ScalarEvolution`, `TargetLibraryInfo`, `AssumptionCache`, `DominatorTree`.
- `llvm/Analysis/IVDescriptors.h` supplies the descriptors under test.
- Synthetic loop IR is used instead of full pass pipelines.

Integration role:
- Guards analysis behavior relied on by vectorization/loop transforms that classify inductions and reductions.
- Verifies that descriptor APIs are robust not just for canonical loops, but also for awkward CFG and operand-shape cases.

Risks:
- Block/header lookup is iterator-position based (`++FI`, repeated increments), so IR reordering in snippets would silently invalidate setup.
- The tests mostly assert classification outcomes, not detailed descriptor payloads beyond a few fields.
- `InvariantStoreNoSCEV` is specifically a crash-regression test; it documents unsupported behavior more than positive functionality.

Study notes:
- FP min/max recognition here is pattern-based on `fcmp` + `select`.
- The “unsupported find last” example is a useful reference for reduction patterns LLVM intentionally rejects.
- `LoopWithPtrToInt` signals prior fragility around SCEV step typing.

## `sources/llvm-project/llvm/unittests/Analysis/InlineAdvisorPlugin/CMakeLists.txt`
Purpose: builds a test-only inline advisor plugin module for analysis unit tests.

Important symbols/configuration:
- Conditional build: enabled on non-Windows/non-Cygwin, or when `LLVM_BUILD_LLVM_DYLIB` is on.
- `unset(LLVM_LINK_COMPONENTS)` intentionally avoids direct linkage to Analysis/Support/Core.
- `add_llvm_library(InlineAdvisorPlugin MODULE BUILDTREE_ONLY ...)` creates a loadable plugin.
- `set_output_directory` places the plugin adjacent to the unit test executable.
- `add_dependencies(... intrinsics_gen)` ensures generated intrinsic artifacts exist first.

Dependencies:
- Relies on LLVM’s plugin-loading model and build macros.
- Depends on `AnalysisTests` consuming the built plugin artifact.

Integration role:
- Encodes the ABI/loading assumptions for dynamic pass plugins used by tests.
- The Windows exclusion documents an important portability constraint: unresolved references in plugins are not acceptable there without dylib support.

Risks:
- Test coverage for this plugin is platform-gated; Windows behavior is intentionally untested/skipped.
- Output-directory coupling assumes nearby placement relative to the test binary.

Study notes:
- The comments are part of the contract: the plugin is expected to resolve core LLVM symbols from the host process, not from explicit link dependencies.

## `sources/llvm-project/llvm/unittests/Analysis/InlineAdvisorPlugin/InlineAdvisorPlugin.cpp`
Purpose: implements a minimal new-pass-manager plugin that registers a custom inline advisor analysis backed by LLVM’s default advisor factory.

Important symbols/configuration:
- `DefaultAdvisorFactory(...)` returns `new DefaultInlineAdvisor(...)`.
- `getDefaultDynamicAdvisorPluginInfo()` returns `PassPluginLibraryInfo` with plugin name `DynamicDefaultAdvisor`.
- `PB.registerAnalysisRegistrationCallback(...)` installs `PluginInlineAdvisorAnalysis` into the `ModuleAnalysisManager`.
- `llvmGetPassPluginInfo()` is the exported weak C entrypoint required by the pass plugin ABI.

Dependencies:
- `llvm/Analysis/InlineAdvisor.h` for `InlineAdvisor`, `DefaultInlineAdvisor`, and `PluginInlineAdvisorAnalysis`.
- `PassBuilder` and `PassPlugin.h` for new-PM plugin registration.
- `FunctionAnalysisManager`, `Module`, `InlineParams`, `InlineContext` are part of the advisor factory signature.

Integration role:
- Serves as a reference/plugin fixture showing how dynamic advisor injection works for unit tests.
- Exercises the plugin ABI and analysis-registration pathway rather than custom advisor logic.

Risks:
- Uses raw `new`; ownership is presumably transferred to the surrounding analysis framework, so lifetime correctness depends on that API contract.
- No custom policy is added; failures here are likely plugin-registration/ABI failures, not advisor-algorithm failures.

Study notes:
- This is the smallest useful advisor plugin shape: factory function + analysis registration + `llvmGetPassPluginInfo`.

## `sources/llvm-project/llvm/unittests/Analysis/InlineCostTest.cpp`
Purpose: tests extraction of `InlineCostFeatures` from a call site, including specific SROA-related feature accounting.

Important symbols/configuration:
- `getCallInFunction` finds the first `CallBase` in a function.
- `getInliningCostFeaturesForCall` builds local `ModuleAnalysisManager`/`FunctionAnalysisManager`, registers `TargetIRAnalysis`, `AssumptionAnalysis`, proxy analyses, and `PassInstrumentationAnalysis`, then calls `getInliningCostFeatures`.
- `InlineCostFeatureIndex::sroa_savings` and `sroa_losses` are explicitly checked.

Dependencies:
- `llvm/Analysis/InlineCost.h` and `InlineModelFeatureMaps.h`.
- Target/assumption analyses and pass manager plumbing are required even for a small unit test.
- Inline IR parsing via `parseAssemblyString`.

Integration role:
- Verifies that the inline cost model’s feature extraction path is runnable in isolation and that SROA heuristics contribute expected feature values.
- Acts as a regression test for analysis-manager setup needed by inline-cost feature collection.

Risks:
- Assumes specific default cost constants (`DefaultInstCost = 5`, `DefaultAllocaCost = 0`), so cost-model tuning can break these tests.
- `getCallInFunction` returns the first call only; test IR must keep call ordering simple.

Study notes:
- The SROA tests model both “savings” and “losses” by whether the pointer escapes through `prevent_sroa`.
- Running `ModulePassManager` just to seed analysis proxies is an important detail if reproducing this setup elsewhere.

## `sources/llvm-project/llvm/unittests/Analysis/InlineOrderPlugin/CMakeLists.txt`
Purpose: builds a test-only inline order plugin module, parallel to the advisor plugin.

Important symbols/configuration:
- Same platform guard and `LLVM_BUILD_LLVM_DYLIB` exception as the advisor plugin.
- `unset(LLVM_LINK_COMPONENTS)` keeps the plugin dependent on host-process symbols.
- `add_llvm_library(InlineOrderPlugin MODULE BUILDTREE_ONLY ...)`.
- Output is placed next to the test executable.
- Depends on `intrinsics_gen` and is wired into `AnalysisTests`.

Dependencies:
- LLVM CMake plugin macros and the dynamic pass plugin loader model.

Integration role:
- Provides the plugin artifact used to test dynamic `InlineOrder` registration and loading behavior.

Risks:
- Same portability caveat as the advisor plugin: skipped on Windows-like configurations without the shared LLVM dylib.
- Folder property differs from the advisor plugin (`"Tests"` vs `"LLVM/Tests"`), which is cosmetic but mildly inconsistent.

Study notes:
- This file mainly documents build-time expectations for dynamically loaded analysis-order customization.

## `sources/llvm-project/llvm/unittests/Analysis/InlineOrderPlugin/InlineOrderPlugin.cpp`
Purpose: implements a dynamic plugin registering a custom `InlineOrder` provider.

Important symbols/configuration:
- `NoFooInlineOrder` wraps `getDefaultInlineOrder(...)` and delegates most behavior.
- `push(CallBase *Elt)` is the customization point; despite the comment, the implementation only pushes calls whose callee name is `"foo"`.
- `NoFooInlineOrderFactory` returns the wrapper.
- `PluginInlineOrderAnalysis(NoFooInlineOrderFactory)` is registered through `PassBuilder`.

Dependencies:
- `llvm/Analysis/InlineOrder.h` provides `InlineOrder` and plugin analysis hooks.
- New-PM plugin APIs: `PassBuilder`, `PassPluginLibraryInfo`.

Integration role:
- Demonstrates dynamic override of the inlining worklist/order policy.
- Acts as an ABI/registration test fixture for plugin-provided inline ordering.

Risks:
- Comment and implementation conflict: “ignore callees named `foo`” but code keeps only `"foo"`. If intentional, the comment is wrong; if not, the policy is inverted.
- `Elt->getCalledFunction()` is dereferenced without a null check, so indirect calls would be unsafe unless excluded by surrounding usage.

Study notes:
- The wrapper pattern is the key idea: compose with `getDefaultInlineOrder` and intercept only selected operations.

## `sources/llvm-project/llvm/unittests/Analysis/LastRunTrackingAnalysisTest.cpp`
Purpose: tests `LastRunTrackingAnalysis`, which lets passes skip reruns when prior executions proved no changes are possible.

Important symbols/configuration:
- Fixture initializes full new-PM analysis manager stack and cross-registers proxies.
- `PassOption` models pass configuration compatibility; lower `Threshold` is considered compatible with a prior larger threshold.
- `ModuleNoopPass` uses `LastRunTrackingInfo::shouldSkip` and `update`, optionally with `PassOption`, and records execution in a bitmask.
- `PassA`/`PassB` are static IDs used to distinguish passes.

Dependencies:
- `llvm/Analysis/LastRunTrackingAnalysis.h`.
- New pass manager registration via `PassBuilder`.
- `OptionalPassInfoMixin` shows these passes may carry option metadata into last-run tracking.

Integration role:
- Verifies the cache/skip protocol for repeated passes inside a `ModulePassManager`.
- Confirms that module modification invalidates later skip assumptions across pass IDs/options.

Risks:
- The semantics of `isCompatibleWith` are encoded in test-local `PassOption`; real users must keep compatibility relations sound or skips become wrong.
- Bitmask-based expected execution order is dense but opaque without the comments.

Study notes:
- Preservation of `LastRunTrackingAnalysis` in `PreservedAnalyses` is essential; otherwise the optimization being tested would be invalidated away.
- The test is a compact spec for skip behavior: same pass/no intervening changes can skip, but stronger options or intervening mutations force rerun.

## `sources/llvm-project/llvm/unittests/Analysis/LazyCallGraphTest.cpp`
Purpose: large regression/behavior suite for `LazyCallGraph`, covering graph formation, SCC/RefSCC structure, dynamic mutation APIs, function deletion/replacement, and split-function updates.

Important symbols/configuration:
- `parseAssembly` parses IR and fatally errors on malformed test input.
- `DiamondOfTriangles` and `DiamondOfTrianglesRefGraph` are canonical fixture graphs used throughout.
- `buildCG` constructs `LazyCallGraph` with `TargetLibraryInfo`.
- `lookupFunction` is a local helper for name-based access.

Dependencies:
- `llvm/Analysis/LazyCallGraph.h` plus IR parsing, verification, and target triple/TLI support.
- Tests exercise many mutation APIs: `insertEdge`, `removeEdge`, `insertIncomingRefEdge`, `switchInternalEdgeToRef`, `switchInternalEdgeToCall`, `removeInternalRefEdges`, `replaceNodeFunction`, `markDeadFunction`, `removeDeadFunctions`, `addSplitFunction`, `addSplitRefRecursiveFunctions`.

Integration role:
- This file is effectively the operational spec for lazy call graph maintenance under IR transforms such as inlining, deletion, splitting, and edge retagging.
- It validates both node-level edges and higher-level SCC / RefSCC ancestry/postorder invariants.

Risks:
- Very stateful tests depend on precise postorder and SCC partitioning; internal algorithmic refactors may require broad expectation updates even if semantics remain valid.
- Some tests mutate live IR and then mutate the graph separately; correctness relies on keeping those steps in sync.
- There are a few debug-only `dbgs()` prints in tests, suggesting difficult-to-debug failure modes.

Study notes:
- Distinguish `Call` edges from `Ref` edges: RefSCCs track reference reachability, SCCs track call cycles within a RefSCC.
- Many mutation APIs preserve object identity for surviving SCC/RefSCCs where possible; tests explicitly check that.
- The split-function tests are especially useful for understanding how newly created functions are integrated after IR outlining/splitting.

## `sources/llvm-project/llvm/unittests/Analysis/LoadsTest.cpp`
Purpose: tests helper routines from `llvm/Analysis/Loads.h` for available-load forwarding, pointer replacement legality, and loop read-only classification.

Important symbols/configuration:
- `parseIR` parses test IR and prints errors tagged as `AnalysisTests`.
- `FindAvailableLoadedValue` is tested with same-base constant-offset stores and mixed address spaces.
- `canReplacePointersIfEqual` / `canReplacePointersInUseIfEqual` are tested across globals, GEPs, null pointers, different address spaces, `icmp`, and `ptrtoint`.
- `isReadOnlyLoop` is exercised with locally allocated memory vs external pointer input.

Dependencies:
- `Loads.h` plus analysis support from `AssumptionCache`, `LoopInfo`, `ScalarEvolution`, `TargetLibraryInfo`, and `DominatorTree`.
- Uses `DataLayout`-sensitive IR, especially for address-space/index-width behavior.

Integration role:
- Guards small but important utility logic used by optimization passes performing load forwarding, pointer reasoning, and loop memory classification.
- The tests show how these utilities behave without alias analysis (`nullptr` AA arguments).

Risks:
- Behavior is strongly dependent on `DataLayout` and provenance/address-space rules; backend or IR semantic shifts could change outcomes.
- `FindAvailableLoadedValueMixedAddrSpaceNullAA` documents a conservative `nullptr` result even when base objects are related through `addrspacecast`.

Study notes:
- Pointer replacement legality is context-sensitive: arbitrary equality is not enough outside special uses like `icmp`/`ptrtoint`.
- `isReadOnlyLoop` also reports non-dereferenceable loads via `NonDerefLoads`, not just a boolean classification.
