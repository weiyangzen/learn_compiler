## `sources/llvm-project/llvm/unittests/Analysis/CGSCCPassManagerTest.cpp`
Purpose: exhaustive unit coverage for LLVM’s new-pass-manager CGSCC layer, especially analysis preservation/invalidation across `Module`, `LazyCallGraph::SCC`, and `Function` scopes, plus call-graph update helpers.

- Important symbols: custom analyses `TestModuleAnalysis`, `TestSCCAnalysis`, `TestFunctionAnalysis`, immutable variant `TestImmutableFunctionAnalysis`; lambda pass wrappers `LambdaModulePass`, `LambdaSCCPass`, `LambdaFunctionPass`; dependency-caching analyses `TestIndirectSCCAnalysis`, `TestDoublyIndirectSCCAnalysis`, `TestIndirectFunctionAnalysis`.
- Configuration/setup: fixture builds a synthetic module with SCCs `(f)`, `(g)`, `(h3,h1,h2)`, `(x)` and registers `TargetLibraryAnalysis`, `LazyCallGraphAnalysis`, pass instrumentation, and all cross-register proxies among `MAM`, `CGAM`, and `FAM`.
- Dependencies: `CGSCCPassManager`, `LazyCallGraph`, `PassManager`, `PassInstrumentation`, `CallGraphUpdater`, `updateCGAndAnalysisManagerForFunctionPass`, `updateCGAndAnalysisManagerForCGSCCPass`, plus IR mutation utilities (`CallInst`, `CastInst`, `ReturnInst`).
- Integration role: documents expected contracts for analysis caching, proxy preservation, outer-analysis invalidation registration, and CG mutation protocols when SCC/function passes rewrite calls or add/remove functions.
- Risks: tests intentionally bypass proper proxy access in some places by using `MAM.getCachedResult` directly because stateful outer-analysis queries through proxies assert; this is test-only but important when studying real pass code. Name-based SCC assertions like `C.getName() == "(g)"` are brittle if formatting changes.
- Study notes: the negative `#ifndef NDEBUG` tests are especially valuable for invariants: new call edges must be modeled before `updateCGAndAnalysisManagerForFunctionPass`, newly created functions must already have call-graph nodes if required, and `CallGraphUpdater` is the supported path for outlining/replacing/removing functions.

## `sources/llvm-project/llvm/unittests/Analysis/CMakeLists.txt`
Purpose: build definition for LLVM `AnalysisTests` unit test target.

- Important configuration: `LLVM_LINK_COMPONENTS` pulls in `Analysis`, `AsmParser`, `CodeGen`, `Core`, `Instrumentation`, `Passes`, `Plugins`, `Support`, `TargetParser`, `TransformUtils`, `IPO`.
- `ANALYSIS_TEST_SOURCES` enumerates all analysis test translation units, including `CGSCCPassManagerTest.cpp`, `IR2VecTest.cpp`, `DXILResourceTest.cpp`, etc.; this file controls manifest-level inclusion order for the test binary.
- Conditional dependency: `MLGO_TESTS TFUtilsTest.cpp` is compiled only when `LLVM_HAVE_TFLITE`; otherwise added to `LLVM_OPTIONAL_SOURCES`.
- Integration role: `add_llvm_unittest_with_input_files(AnalysisTests ...)` creates the gtest executable, adds `intrinsics_gen` dependency, and links `LLVMTestingSupport`; plugin subdirectories `InlineAdvisorPlugin` and `InlineOrderPlugin` are included afterward.
- Platform risk: AIX-specific linker flag `-Wl,-brtl` is injected for runtime plugin symbol binding; failures on AIX plugin tests likely trace here.

## `sources/llvm-project/llvm/unittests/Analysis/CallGraphTest.cpp`
Purpose: compile-time/runtime sanity test for `GraphTraits` specializations on `llvm::CallGraph`.

- Important symbols: template helper `canSpecializeGraphTraitsIterators`, tests `GraphTraitsSpecialization` and `GraphTraitsConstSpecialization`.
- Dependencies: `llvm/Analysis/CallGraph.h`, `GraphTraits<Ty *>`, `GraphTraits<NodeRef>`, minimal `Module`/`LLVMContext`.
- Integration role: verifies graph APIs expose correct node iterator/reference types for both mutable and const `CallGraph*`; this underpins generic graph algorithms and graph writers operating on call graphs.
- Risks: this is mostly type-contract coverage, not semantic call-graph validation. Regressions here typically indicate template specialization drift rather than algorithmic bugs.
- Study note: the test checks dereference types of `nodes_begin/end` and `child_begin/end`, so it is primarily guarding interface compatibility for generic graph consumers.

## `sources/llvm-project/llvm/unittests/Analysis/CaptureTrackingTest.cpp`
Purpose: validates pointer capture analysis limits and per-use reporting behavior.

- Important symbols: `PointerMayBeCaptured`, `PointerMayBeCapturedBefore`, custom `CollectingCaptureTracker` overriding `captured` and `tooManyUses`.
- Dependencies: parsed IR via `parseAssemblyString`, `DominatorTree`, `ReturnInst`, `cmpxchg`, operand bundles, and nocapture call attributes.
- Integration role: confirms `MaxUsesToExplore` cutoff behavior for both whole-function and before-instruction capture queries, and ensures repeated uses within one instruction are each surfaced as distinct `Use` records.
- Risks: expectations depend on exact operand numbering, including operand bundle positions and `cmpxchg` operand ordering; internal IR operand layout changes would break tests.
- Study notes: `MultipleUsesInSameInstruction` is the key behavioral spec: capture tracking is use-granular, not instruction-granular.

## `sources/llvm-project/llvm/unittests/Analysis/ConstraintSystemTest.cpp`
Purpose: tests satisfiability and implication queries for `llvm::ConstraintSystem`.

- Important symbols: `ConstraintSystem::addVariableRow`, `mayHaveSolution()`, `isConditionImplied(...)`.
- Dependencies: only `ConstraintSystem.h` plus gtest; rows are encoded directly as integer coefficient vectors representing linear inequalities.
- Integration role: acts as executable documentation for row encoding, contradiction detection, transitive implication, and overflow-safe failure behavior.
- Risks: readability is low unless the row convention is already known; comments are essential because `{10,1,1}`-style rows are opaque. One comment typo repeats the wrong inequality text, so trust assertions more than prose.
- Study notes: the overflow test explicitly expects `isConditionImplied` to return `false` on arithmetic overflow rather than prove an unsafe fact.

## `sources/llvm-project/llvm/unittests/Analysis/CtxProfAnalysisTest.cpp`
Purpose: verifies `CtxProfAnalysis` helpers recover instrumentation IDs inserted by context-sensitive PGO instrumentation.

- Important symbols: fixture `CtxProfAnalysisTest`, `PGOInstrumentationGen(PGOInstrumentationType::CTXPROF)`, `CtxProfAnalysis::getCallsiteInstrumentation`, `CtxProfAnalysis::getBBInstrumentation`.
- Dependencies: full pass-manager stack via `PassBuilder`, `ModuleAnalysisManager`, `FunctionAnalysisManager`, `CGSCCAnalysisManager`, `LoopAnalysisManager`, plus `PGOInstrumentation`.
- Integration role: checks that instrumented callsites in `foo` receive IDs `0,1`, inline asm callsites are ignored, non-instrumented callsites return `nullptr`, and only selected basic blocks expose BB instrumentation IDs.
- Risks: behavior depends on the exact instrumentation pass shape; if PGO insertion changes intrinsic placement or numbering policy, these tests will need synchronized updates.
- Study notes: the test IR includes direct calls, indirect calls, entrypoints, and inline asm specifically to distinguish supported vs unsupported callsite instrumentation lookups.

## `sources/llvm-project/llvm/unittests/Analysis/DDGTest.cpp`
Purpose: unit tests for `DataDependenceGraph` construction and edge normalization.

- Important symbols: helper `runTest`, `DataDependenceGraph`, `DDGNode`, `DDGEdge`, `PiBlockDDGNode`, `findEdgesTo`, `getDependencies`.
- Dependencies: `AliasAnalysis`, `AssumptionCache`, `BasicAliasAnalysis`, `LoopInfo`, `ScalarEvolution`, `DependenceInfo`, `TargetLibraryInfo`; tests build full loop-analysis context manually.
- Integration role: first test validates recovered loop-carried anti-dependence distance information; second verifies pi-block formation deduplicates parallel edges of the same kind/direction.
- Risks: these tests are highly coupled to exact loop structure and dependence classification. Small changes in dependence reasoning, pi-block formation, or memory-edge canonicalization can shift counts.
- Study notes: the pi-block test is useful when studying DDG compression rules: memory and def-use duplicates should collapse when nodes are grouped into a pi-block.

## `sources/llvm-project/llvm/unittests/Analysis/DXILResourceTest.cpp`
Purpose: validates DXIL resource type interpretation, annotation bitfields, and metadata emission for many HLSL resource kinds.

- Important symbols: local `MDBuilder`, assertion helpers `EXPECT_MDEQ` and `EXPECT_PROPS_EQ`, core types `dxil::ResourceTypeInfo` and `dxil::ResourceInfo`.
- Dependencies: `DXILResource.h`, `TargetExtType`, `DataLayout`, `GlobalVariable`, metadata APIs (`MDTuple`, `MDString`, `ConstantAsMetadata`).
- Integration role: covers SRV/UAV/raw buffer/structured buffer/typed texture/multisample texture/feedback texture/cbuffer/sampler cases, including flags like `GloballyCoherent`, ROV, counter direction, resource kind, element type/count, stride/alignment, and emitted metadata tuple structure.
- Risks: tests rely on hard-coded annotation integers and metadata tuple layouts; these are effectively ABI checks for DXIL lowering metadata, so intentional format changes will require broad updates.
- Study notes: the file is a compact catalog of how LLVM models DXIL resources through target extension types and how those map to annotation payloads.

## `sources/llvm-project/llvm/unittests/Analysis/DomTreeUpdaterTest.cpp`
Purpose: broad behavioral coverage for `DomTreeUpdater` in eager and lazy modes, including block deletion, entry replacement, deduplication, critical-edge handling, and post-inlining CFG surgery.

- Important symbols: `DomTreeUpdater`, `DominatorTree`, `PostDominatorTree`, `applyUpdates`, `applyUpdatesPermissive`, `deleteBB`, `callbackDeleteBB`, `flush`, `recalculate`, `splitCriticalEdge`.
- Dependencies: IR parser, CFG/IR mutation utilities, `InlineFunction`, `SplitAllCriticalEdges`, `BasicBlockUtils`, `Cloning`, `PostDominators`.
- Integration role: specifies how DTU queues or immediately applies CFG updates, when block deletion is immediate vs deferred, how duplicate/invalid updates are filtered, and how DT/PDT pending states interact in lazy mode.
- Risks: many assertions depend on precise ordering of “mutate CFG first, then tell DTU.” Violating that ordering is a real pass author hazard and is repeatedly emphasized by comments.
- Study notes: the inline/reachability tests are valuable for tricky EH CFGs; they show that dominance updates after inlining can require stepwise edge insert/delete handling rather than naive full replacement assumptions.

## `sources/llvm-project/llvm/unittests/Analysis/EphemeralValuesCacheTest.cpp`
Purpose: tests caching behavior of `EphemeralValuesCache` around `llvm.assume`-driven ephemeral values.

- Important symbols: fixture `EphemeralValuesCacheTest`, `AssumptionCache`, `EphemeralValuesCache::ephValues()`, `clear()`.
- Dependencies: parsed IR with `llvm.assume`, module/function IR traversal, gmock `UnorderedElementsAre`.
- Integration role: verifies initial ephemeral set computation, cache reuse across repeated queries, and explicit invalidation semantics after IR mutation.
- Risks: the test intentionally shows stale results persist until `clear()` is called, so users of `EphemeralValuesCache` must manage invalidation correctly after erasing assumptions/conditions.
- Study notes: ephemeral values here include both the assume calls and their condition instructions.

## `sources/llvm-project/llvm/unittests/Analysis/FunctionPropertiesAnalysisTest.cpp`
Purpose: large validation suite for `FunctionPropertiesInfo` and incremental `FunctionPropertiesUpdater`, including detailed metrics, IR2Vec embeddings, and inlining-induced updates.

- Important symbols: fixture `FunctionPropertiesAnalysisTest`, `buildFPI`, `invalidate`, `FunctionPropertiesUpdater`, CLI flags `EnableDetailedFunctionProperties`, `BigBasicBlockInstructionThreshold`, `MediumBasicBlockInstrutionThreshold`, and IR2Vec weights `OpcWeight`, `TypeWeight`, `ArgWeight`.
- Dependencies: `FunctionPropertiesAnalysis`, `IR2Vec`, `LoopInfo`, `DominatorTree`, `PassBuilder`, `InlineFunction`, `PassInstrumentationAnalysis`; fixture seeds dummy IR2Vec vocab through `IR2VecVocabAnalysis`.
- Integration role: checks baseline metrics, detailed block/instruction/operand/call-return counters, loop metrics, critical edges, vector-return counts, and most importantly whether incremental updater results after inlining match full recomputation.
- Risks: tests mutate global `cl::opt` settings and IR2Vec weights; fixture restores weights in `TearDown`, but similar real tests must guard global option leakage. Some external declarations for thresholds are typed as `cl::opt<bool>` in this file, which is notable when interpreting threshold-related assertions.
- Study notes: the strongest signal is that `FunctionPropertiesUpdater::finishAndTest(FAM)` is repeatedly compared against recomputed `FunctionPropertiesInfo`, making this file a spec for safe incremental maintenance across many CFG/EH/inlining edge cases.

## `sources/llvm-project/llvm/unittests/Analysis/GlobalsModRefTest.cpp`
Purpose: verifies `GlobalsAAResult::analyzeModule` respects explicit memory-effect attributes even on `optnone` functions.

- Important symbols: `GlobalsAAResult::analyzeModule`, `getMemoryEffects`, `MemoryEffects::unknown/none/readOnly`.
- Dependencies: `GlobalsModRef`, `CallGraph`, `TargetLibraryInfo`, parsed IR, `Triple`.
- Integration role: confirms module-level globals AA reports `unknown` for plain `optnone`, `none` for `optnone readnone`, and `readOnly` for `optnone readonly`.
- Risks: narrow scope; it does not exercise alias graph structure, only attribute propagation. Still useful because `optnone` can accidentally suppress optimizations but should not erase semantic attributes.
- Study note: the test constructs `TargetLibraryInfo` manually and feeds a real `CallGraph` because `analyzeModule` expects both.

## `sources/llvm-project/llvm/unittests/Analysis/GraphWriterTest.cpp`
Purpose: smoke test that CFG graph emission to DOT files succeeds with and without full node detail.

- Important symbols: fixture `GraphWriterTest`, helper `writeCFGToDotFile`, `DOTFuncInfo`, `WriteGraph`, local `ASSERT_NO_ERROR` macro.
- Dependencies: `GraphWriter.h`, `CFGPrinter.h`, temp-dir support from `llvm/Testing/Support/SupportHelpers.h`, raw file streams, parsed IR.
- Integration role: ensures graph-writing infrastructure can serialize a function CFG to disk without requiring optional analyses like BPI.
- Risks: no output-content validation, only successful file creation/write. Regressions in DOT formatting would not be caught unless they turn into write-time failures.
- Study note: the comment explicitly states BPI is intentionally omitted, so this test documents that `WriteGraph` should tolerate absent branch probability info.

## `sources/llvm-project/llvm/unittests/Analysis/IR2VecTest.cpp`
Purpose: comprehensive unit coverage for IR2Vec embedding math, vocabulary indexing/loading, and symbolic vs flow-aware embedder behavior.

- Important symbols: `Embedding`, `Vocabulary`, `VocabStorage`, abstract `Embedder`, concrete creation via `Embedder::create(IR2VecKind::Symbolic|FlowAware, ...)`, helper fixture `IR2VecTestFixture`, temp-file fixture `VocabFileTest`.
- Dependencies: IR core classes, JSON/file-system support, `llvm/Support/Error`, instruction/type metadata, gmock matchers, death tests in debug builds.
- Integration role: covers vector algebra semantics, bounds/dimension assertions, deterministic instruction/basic-block/function embeddings, vocabulary slot mapping for opcodes/types/operands/predicates, dummy vocab generation, JSON file loading with weights, and storage flattening/iteration.
- Risks: many expectations are tied to dummy vocabulary constants and current opcode/type canonicalization tables; changes to `Instruction.def`, canonical type mapping, or default weights can ripple widely. Death tests also assume debug assertions remain stable.
- Study notes: this file doubles as the best visible spec for IR2Vec’s public surface: how embeddings combine, how vocab slots are laid out, and how symbolic vs flow-aware embeddings differ at instruction and function scope.
