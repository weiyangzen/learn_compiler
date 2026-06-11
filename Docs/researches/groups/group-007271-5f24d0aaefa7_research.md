## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/SchedulerTest.cpp`
- Purpose: unit-tests `sandboxir::Scheduler`, `SchedBundle`, `DependencyGraph`, and `ReadyListContainer` using parsed IR plus LLVM AA/TLI/DT setup from `SchedulerTest::parseIR` and `getAA`; helpers include `getBasicBlockByName`.
- Coverage/integration: exercises bundle clustering/reassignment/erase callbacks, legality of bottom-up and top-down scheduling, trim/reschedule behavior, back-to-back bundle placement, cross-basic-block rejection, DAG notification on inserted instructions, ready-list ordering (PHI > non-PHI > terminator, then program order), and internal-state probes via `SchedulerInternalsAttorney`; main risks are tight coupling to scheduler invariants and manual DAG mutation (`DAG.extend`, `Sched.clear`) that can make tests brittle if internals change.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/SeedCollectorTest.cpp`
- Purpose: validates `SeedBundle`, memory-specialized bundles (`StoreSeedBundle`, `LoadSeedBundle`), `SeedContainer`, and `SeedCollector`; builds real `ScalarEvolution`/`LoopInfo` state and uses `SeedBundleForTest` to expose the abstract base behavior.
- Coverage/integration: checks used-lane bookkeeping, slicing by bit budget, memory-order insertion via SCEV, bundle grouping of consecutive/gapped/vector/mixed-type loads/stores, optional `AllowDiffTypes`, iterator skipping of fully-used bundles, and erase callbacks when seeds are removed; notable risks are dependence on exact memory-order reasoning and an acknowledged iterator/range-size mismatch around used bundles.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/SandboxVectorizer/VecUtilsTest.cpp`
- Purpose: covers `sandboxir::VecUtils` helpers for vector lane/type reasoning, memory consecutiveness, pack/unpack recognition, scalar-type unification, and lane enumeration; test fixture supplies `ScalarEvolution`, `DataLayout`, and SandboxIR wrappers.
- Coverage/integration: validates `getNumElements`, `getElementType`, `areConsecutive` across scalar/vector/mixed loads and odd GEP element types, `getNumLanes`, `getWideType`, `getCombinedVectorTypeFor`, CFG-order helpers like `getLowest`/`getLastPHIOrSelf`, common-scalar-type detection, power-of-two flooring, `matchPack`, `unpack`, and `enumerateLanes`; study note is that many assertions are debug-only contract checks, so these tests double as API precondition documentation.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPDomTreeTest.cpp`
- Purpose: tests `VPDominatorTree` over synthetic VPlan CFGs built from `VPBasicBlock`, `VPRegionBlock`, and `VPInstruction` nodes, using `VPlanTestBase`.
- Coverage/integration: verifies dominance, nearest common dominator, dominator-tree children, and `properlyDominates` for plain, nested, and replicate regions, including cycles inside regions; risk is structural brittleness because tests encode exact region parenting and child ordering, not just semantic dominance.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPPostDomFrontierTest.cpp`
- Purpose: validates post-dominator frontier computation on VPlan graphs via `VPPostDominatorTree` plus `DominanceFrontierBase<VPBlockBase, true>`.
- Coverage/integration: builds single-exit and multi-exit VPlan CFGs and checks exact frontier membership for each block, ensuring VPlan CFG nodes interoperate with LLVM’s generic dominance-frontier analysis; study note is that this is pure graph-shape coverage, with no recipe-level behavior involved.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanHCFGTest.cpp`
- Purpose: regression-tests hierarchical CFG construction from real loop IR into `VPlan`, plus conversion of generic `VPInstruction`s into more specific recipe classes.
- Coverage/integration: `buildVPlan`/`buildVPlan0` output is inspected for block topology, recipe sequence, operand wiring, and DOT printing for single-exit and multi-exit loops; `VPlanTransforms::tryToConvertVPInstructionsToVPRecipes` is checked to rewrite the vector-body instruction stream into typed recipes like `VPWidenPHIRecipe`, `VPWidenGEPRecipe`, and `VPWidenMemoryRecipe`.
- Risks/study notes: string-equality checks against full DOT dumps are high-signal but fragile to harmless printer changes; this file is a good map of expected VPlan HCFG shape after canonical IV, middle block, and scalar epilogue construction.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanPatternMatchTest.cpp`
- Purpose: tests the matcher DSL in `VPlanPatternMatch` against small hand-built VPlan fragments.
- Coverage/integration: covers `m_ScalarIVSteps`, `m_CanonicalIV`, and `m_GetElementPtr` by creating values with `VPBuilder` (`createScalarIVSteps`, `createPtrAdd`, `createWidePtrAdd`) and asserting positive/negative matches; risk is low, but behavior is tightly tied to how builder helpers encode these patterns.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanTest.cpp`
- Purpose: broad behavior suite for core VPlan IR classes: `VPInstruction`, `VPValue`, `VPRecipeBase` subclasses, CFG utilities, printing/cloning, symbolic values, SCEV lowering, and trait/cast behavior.
- Coverage/integration: tests list operations (`insertBefore`, `moveBefore/After`, `eraseFromParent`), def-use rewrites, block traversal/reassociation/splitting, DOT/text dumps, duplication, many `isa`/`cast` paths for recipe subclasses, side-effect/memory-query APIs, symbolic VF/UF materialization rules, `vputils::isUniformAcrossVFsAndUFs`, and a custom multi-def recipe (`VPDoubleValueDef`) to validate multi-result def-use chains.
- Risks/study notes: this is effectively the semantic contract file for VPlan IR internals; many checks rely on exact printing or slot numbering, so refactors to diagnostics or recipe layout will ripple here even without functional regressions.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanTestBase.h`
- Purpose: shared test scaffolding for VPlan unit tests; `VPlanTestIRBase` parses LLVM IR, runs loop analyses, and builds VPlans, while `VPlanTestBase` constructs synthetic empty plans around a `scalar.header`.
- Important symbols/integration: `parseModule`, `doAnalysis`, `buildVPlan`, and `buildVPlan0` orchestrate `LoopInfo`, `DominatorTree`, `AssumptionCache`, `ScalarEvolution`, `TargetLibraryInfo`, induction discovery, canonical-IV insertion, early-exit handling, middle checks, and optional loop-region creation; this header is the glue layer many VPlan tests depend on, so builder-pipeline changes must stay aligned with its helper assumptions.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanUncountableExitTest.cpp`
- Purpose: targets VPlan support for uncountable early exits and recipe discovery around combined exit conditions.
- Coverage/integration: helper `combineExitConditions` rewrites an early-exit plus latch-exit plan into `MaskedCond`, `AnyOf`, `Or`, and `BranchOnCond` form, then `vputils::getRecipesForUncountableExit` is expected to recover the relevant condition-building recipes and GEPs; negative coverage ensures countable-only loops return no match.
- Risks/study notes: the helper mutates CFG and terminators manually, so the tests are sensitive to exact latch/middle-block layout produced by `buildVPlan0`.

## `sources/llvm-project/llvm/unittests/Transforms/Vectorize/VPlanVerifierTest.cpp`
- Purpose: validates `verifyVPlanIsValid` and `VerifyEachVPlan` failure paths for malformed VPlan IR and CFGs.
- Coverage/integration: includes use-before-def in same/different blocks, non-dominating phi inputs, region-parent mismatches, malformed header PHIs, scalar-header/exit `VPIRPhi` operand-count errors, duplicate-successor acceptance for conditional branches, and latch/header verification for `BranchOnTwoConds`; stderr capture asserts specific verifier diagnostics, so this file documents expected verifier messages as well as invariants.
- Risks/study notes: message-string matching makes these tests brittle to wording changes, but they are valuable as executable documentation of verifier guarantees.

## `sources/llvm-project/llvm/unittests/XRay/CMakeLists.txt`
- Purpose/configuration: defines the `XRayTests` unittest target, linked against LLVM components `Support` and `XRay`, with sources for FDR, graph, and profile tests.
- Integration/risk: adds a dependency on `intrinsics_gen` and links `LLVMTestingSupport`; the file is the build manifest for this test shard, so missing sources or link-component drift will surface here first.

## `sources/llvm-project/llvm/unittests/XRay/FDRBlockIndexerTest.cpp`
- Purpose: checks `xray::BlockIndexer` on synthetic FDR v3 blocks built with `LogBuilder`.
- Coverage/integration: verifies indexing by `(pid, tid)` and that `BufferExtents` is excluded from indexed record counts while per-thread block grouping is preserved across flushes; explicit FIXME notes older v1/v2 formats are not yet covered here.

## `sources/llvm-project/llvm/unittests/XRay/FDRBlockVerifierTest.cpp`
- Purpose: validates `BlockVerifier` over indexed or standalone FDR blocks.
- Coverage/integration: includes valid v3 blocks, tolerated omissions (`PIDRecord`, `BufferExtents`), ignoring records after `EndBufferRecord`, and rejecting malformed version-2-style record sequences; it uses `llvm/Testing/Support/Error.h` matchers for success/failure paths.
- Risks/study notes: the “missing” tests show verifier semantics are permissive in some cases, so this file is important for understanding what the verifier treats as malformed versus merely incomplete.

## `sources/llvm-project/llvm/unittests/XRay/FDRProducerConsumerTest.cpp`
- Purpose: typed round-trip tests for FDR record serialization/deserialization across writer, file-header reader, producer, and consumer layers.
- Coverage/integration: template specializations construct each record kind, `FDRTraceWriter` emits a buffer with `BufferExtents`, `FileBasedRecordProducer` rehydrates records, `LogBuilderConsumer` stores them, and a second writer must reproduce identical payload bytes; separate typed suites cover pre-v5 and v5-only record sets.
- Risks/study notes: this is wire-format compatibility coverage, so failures here likely indicate ABI/encoding drift rather than logic bugs in higher-level analysis.

## `sources/llvm-project/llvm/unittests/XRay/FDRRecordPrinterTest.cpp`
- Purpose: tests human-readable formatting of XRay FDR records via `RecordPrinter`.
- Coverage/integration: template helpers generate record instances and expected strings for generic record kinds; explicit tests cover `FunctionRecord` enter/exit/tail-exit/enter-arg variants; risk is limited to formatting churn, but this file fixes the intended CLI/debug text surface.

## `sources/llvm-project/llvm/unittests/XRay/FDRRecordsTest.cpp`
- Purpose: higher-level integration tests combining `LogBuilder`, `BlockIndexer`, `BlockVerifier`, `BlockPrinter`, and `RecordPrinter`.
- Coverage/integration: builds realistic v5-era blocks with function and custom/typed event records, checks thread grouping in indexes, verifies block validity, and ensures printing yields non-empty output; this complements narrower unit tests by exercising the common end-to-end path from records to indexed/verified/printed blocks.

## `sources/llvm-project/llvm/unittests/XRay/FDRTraceWriterTest.cpp`
- Purpose: validates `FDRTraceWriter` by writing complete trace streams for XRay FDR log versions 1, 2, and 3 and reloading them through `loadTrace`.
- Coverage/integration: checks version-specific block composition (`PIDRecord` in v3, no PID in v2, explicit `EndBufferRecord` and manual padding in v1) and asserts decoded `XRayRecord` fields such as function id, thread id, CPU, and event type.
- Risks/study notes: this is another binary-compatibility test; version-specific padding and header behavior are especially easy to break during format maintenance.

## `sources/llvm-project/llvm/unittests/XRay/GraphTest.cpp`
- Purpose: generic tests for `llvm::xray::Graph<VAttr, EAttr, unsigned>`, instantiated for mutable and const graphs.
- Coverage/integration: verifies vertex/edge insertion, copy/move semantics, map-style accessors, `at`/`count`, iteration over vertices/edges, and `inEdges`/`outEdges` consistency; the fixture constructs a small directed graph with deterministic attribute formulas to validate both structure and stored payloads.
- Risks/study notes: this is container-contract coverage; the tests reveal that edge insertion materializes referenced vertices and that `at` returns `Expected`-style errors for missing entries.

## `sources/llvm-project/llvm/unittests/XRay/ProfileTest.cpp`
- Purpose: exercises `xray::Profile` storage and profile-merging helpers.
- Coverage/integration: tests path interning/expansion, block validation, copy/move behavior, and two aggregation strategies: `mergeProfilesByThread` preserves thread dimension while `mergeProfilesByStack` collapses it to thread `0`; accumulation with `std::accumulate` is also covered.
- Risks/study notes: these tests define the expected semantics for path identity and merge aggregation fields (`CallCount`, `CumulativeLocalTime`), which matters for downstream profile consumers.

## `sources/llvm-project/llvm/unittests/tools/CMakeLists.txt`
- Purpose/configuration: top-level unittest build manifest for tool-related test directories.
- Integration/risk: conditionally includes `llvm-cfi-verify` only when `LLVM_TARGETS_TO_BUILD` matches `X86`, and always adds `llvm-exegesis`, `llvm-profdata`, `llvm-profgen`, and `llvm-mca`; platform/target gating here determines which tool test suites exist in a given build.
