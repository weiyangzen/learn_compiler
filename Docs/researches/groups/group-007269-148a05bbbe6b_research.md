## `sources/llvm-project/llvm/unittests/Transforms/Scalar/LoopPassManagerTest.cpp`

- Purpose: exhaustive unit coverage for the new-pass-manager loop pipeline, especially loop analysis caching/invalidation, cross-manager proxy behavior, indirect invalidation, loop-nest adaptors, and dynamic loop tree mutation via `LPMUpdater`.
- Important symbols:
  - `MockAnalysisHandleBase` / `MockPassHandleBase`: reusable gMock wrappers that synthesize analysis/pass types compatible with LLVM pass manager APIs.
  - `MockLoopAnalysisHandleTemplate`, `MockLoopPassHandle`, `MockLoopNestPassHandle`, `MockFunctionPassHandle`, `MockModulePassHandle`: typed test doubles for loop/function/module analyses and passes.
  - `HasName`: matcher used to make expectation sequences readable against IR object names.
  - `LoopPassManagerTest`: fixture that builds an IR module with nested loops, registers analyses/proxies/instrumentation, and exposes `getLoopAnalysisResult`.
- Dependencies/configuration: heavily depends on `LoopPassManager`, `LoopAnalysisManager`, `FunctionAnalysisManager`, `ModuleAnalysisManager`, proxy analyses, bundled loop standard analyses (`DT`, `LI`, `MemorySSA`, `SE`, etc.), plus gMock sequencing (`InSequence`, `Sequence`, `Invoke`, `DoDefault`).
- Integration role: documents the contract between loop passes and the pass-manager ecosystem:
  - loop analyses can be preserved selectively;
  - outer function/module invalidation propagates through proxies;
  - bundled analysis invalidation clears loop caches;
  - `LPMUpdater` must preserve correct postorder visitation when inserting/deleting child/sibling/top-level loops;
  - loop-nest adaptors switch between single-loop and loop-nest mode.
- Risks:
  - tests are tightly coupled to traversal order and exact invalidation order, so internal scheduling changes can break them without user-visible regressions;
  - IR mutation tests manually update dominator tree / loop info and assume no PHIs or simple dominance cases in some helpers (`EraseLoop`), so they validate pass-manager mechanics more than general mutation helpers;
  - pointer reuse after loop deletion is explicitly tested, implying cache key reuse bugs are a concern.
- Study notes: read `Basic`, `FunctionPassInvalidationOfLoopAnalyses`, `ModulePassInvalidationOfLoopAnalyses`, `IndirectInvalidation`, `IndirectOuterPassInvalidation` first for cache semantics; then `LoopChildInsertion`, `LoopPeerInsertion`, `LoopDeletion` for worklist/update behavior; `HandleLoopNestPass` shows adaptor mode boundaries.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/ASanStackFrameLayoutTest.cpp`

- Purpose: validates stack variable packing and shadow-byte encoding produced by `ComputeASanStackFrameLayout`, `ComputeASanStackFrameDescription`, `GetShadowBytes`, and `GetShadowBytesAfterScope`.
- Important symbols:
  - `ShadowBytesToString`: renders ASan shadow markers into compact strings using `L/R/M/S` and raw byte counts.
  - `TEST_LAYOUT`: macro that computes layout and checks frame description plus normal and after-scope shadow bytes.
  - `VAR`: macro generating `ASanStackVariableDescription` fixtures with name/size/lifetime/alignment/line info.
- Dependencies/configuration: depends on `ASanStackFrameLayout.h`, `ArrayRef`, `SmallVector`, and ASan magic constants like `kAsanStackLeftRedzoneMagic`, `kAsanStackUseAfterScopeMagic`.
- Integration role: locks down ABI-relevant sanitizer frame layout details: redzone sizing, alignment handling, variable ordering, line-number formatting in descriptions, and use-after-scope poisoning behavior across granularities 8 and 32.
- Risks:
  - tests rely on exact textual encodings of shadow bytes, so even benign layout heuristic changes require broad fixture updates;
  - coverage is table-driven and strong for scalar cases, but visible tests do not probe nontrivial target data layouts or mixed-address-space scenarios.
- Study notes: compare `a8_1`, `a16_1`, `a41_1`, `a105_1`, `a200_1` across granularities to see when partial-byte counts become `0/1/8/9/16` textual fragments and when after-scope bytes flip to `S`.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/BasicBlockUtilsTest.cpp`

- Purpose: regression and behavior tests for CFG/block utility helpers such as unreachable-block removal, edge splitting, critical-edge splitting, landing-pad predecessor splitting, block splitting before PHIs, and coroutine-specific edge classification.
- Important symbols:
  - local helpers `parseIR` and `getBasicBlockByName`.
  - APIs under test: `EliminateUnreachableBlocks`, `SplitEdge`, `splitBasicBlockBefore`, `splitBlockBefore`, `SplitBlockPredecessors`, `SplitAllCriticalEdges`, `SplitIndirectBrCriticalEdges`, `isPresplitCoroSuspendExitEdge`, `printBasicBlock`.
- Dependencies/configuration: exercises interactions with `DominatorTree`, `DomTreeUpdater`, `LoopInfo`, `MemorySSAUpdater`, `PostDominatorTree`, `BranchProbabilityInfo`, `BlockFrequencyInfo`, `AAResults`, and EH/landingpad IR.
- Integration role: verifies these utilities preserve or update analysis state correctly when CFG is rewritten. Several tests explicitly confirm DT/LI/MSSA/PDT validity after transformations.
- Risks:
  - many tests assert structural properties but not full IR equality, so subtle metadata or profile preservation bugs may slip through;
  - EH tests show `SplitEdge` intentionally refuses EH pad edges, a constraint important for callers to respect;
  - `splitBasicBlockBefore` has a debug-only death test for multi-incoming PHIs, highlighting a precondition rather than graceful runtime handling.
- Study notes: `SplitEdge_ex3` and `SplitEdge_ex4` are the highest-value cases for analysis preservation and EH corner cases; `SplitLoopCriticalEdge` shows combined `MergeIdenticalEdges` and `PreserveLCSSA` behavior; `BasicBlockPrintable` documents printable null behavior as `"<nullptr>"`.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CMakeLists.txt`

- Purpose: defines the `UtilsTests` unittest target and its LLVM link dependencies.
- Important configuration:
  - `LLVM_LINK_COMPONENTS` includes `Analysis`, `AsmParser`, `BitWriter`, `Core`, `ProfileData`, `Support`, `TransformUtils`, `Passes`, `Vectorize`.
  - `add_llvm_unittest(UtilsTests ...)` enumerates the transform utility test sources compiled into the suite.
- Dependencies/integration role: this is the build-time manifest tying the visible `Transforms/Utils` unit tests to the LLVM component graph; inclusion of `AsmParser` explains the frequent `parseAssemblyString` usage in tests, and `ProfileData` supports tests touching profiling metadata.
- Risks:
  - missing a source file here silently excludes its coverage from the test binary;
  - link-component drift can mask undeclared dependencies until build or platform variation exposes them.
- Study notes: use this file as the authoritative scope for the `UtilsTests` target, but not as proof of per-test runtime dependency beyond link-time availability.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CallPromotionUtilsTest.cpp`

- Purpose: validates indirect-call promotion utilities, covering vtable-based direct-call promotion, legality checks, vtable comparison expansion, and context-profile updates after promotion.
- Important symbols:
  - `tryPromoteCall`: main simplification target for devirtualization-like cases.
  - `getVTableAddressPointOffset`: helper computing an address-point constant into a vtable global.
  - `promoteCallWithVTableCmp`: rewrites an indirect call into guarded direct call(s) using vtable compares.
  - `promoteCallWithIfThenElse`: promotion path integrated with context profile (`CtxProfAnalysis`).
- Dependencies/configuration: uses `CallPromotionUtils`, `CtxProfAnalysis`, IR building helpers, metadata builders, `PGOCtxProfReader/Writer`, temporary profile file helpers, and profile YAML parsing.
- Integration role:
  - tests common virtual-call patterns from IR and member-function-pointer lowering;
  - verifies promotion refuses malformed/non-legal cases: missing FP load chain, missing vtable init, external/empty vtable, null FP, signature mismatch;
  - verifies profile-aware promotion rewrites context profile counters/callsites coherently.
- Risks:
  - many fixtures depend on exact IR shapes for vtable loads and address points, so optimizer or frontend lowering changes can invalidate promotion pattern matching;
  - profile test is string-compared against YAML output, making it sensitive to serialization ordering and counter aggregation policy.
- Study notes: `TryPromoteCall` and `TryPromoteCall_MemberFunctionCalls` show the positive matching shape; `TryPromoteCall_Legality` shows that discovering a callee is insufficient without ABI-compatible signature; `PromoteWithIcmpAndCtxProf` is the key cross-cutting test for transformation plus profile maintenance.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CloningTest.cpp`

- Purpose: broad validation of instruction/function/module cloning helpers, with emphasis on flags/attributes propagation, CFG duplication helpers, loop cloning, debug info remapping, metadata cloning policy, compile-unit handling, comdats/ifuncs, and block-address remapping.
- Important symbols:
  - `CloneInstruction` fixture: tests per-instruction clone semantics (`nuw/nsw`, `inbounds`, `exact`).
  - `DuplicateInstructionsInSplitBetween`, `cloneLoopWithPreheader`, `CloneFunctionInto`, `CloneFunction`, `CloneModule`, `CloneBasicBlock`, `RemapSourceAtom`, `mapAtomInstance`.
  - `CloneFunc` / `CloneModule` fixtures build rich DI scenarios and cloned modules.
- Dependencies/configuration: heavy use of `Cloning.h`, `ValueMapper`, debug metadata APIs (`DIBuilder`, `DebugInfoFinder`, `DILocation`, `DISubprogram`, retained nodes), `LoopInfo`, `DomTreeUpdater`, verifier, comdat/ifunc IR constructs.
- Integration role:
  - establishes what semantic properties are preserved during cloning;
  - verifies debug info duplication rules distinguish local-vs-inlined metadata correctly;
  - confirms cross-module cloning creates distinct compile units rather than sharing metadata nodes;
  - confirms global initializers containing `BlockAddress` are rewritten to cloned blocks.
- Risks:
  - debug-info tests are highly metadata-graph-specific and can fail on legitimate representation changes;
  - several expectations depend on `ValueToValueMapTy` metadata remapping behavior, which is subtle and easy to regress during cloning refactors;
  - tests cover many cloning paths in one file, so failures may be broad but diagnosis still local to specific fixtures.
- Study notes: start with `OverflowBits`, `CallingConvention`, and `DuplicateInstructionsInSplitBetween` for core mechanics; then `CloneFunc` and `CloneModule` tests for DI policy; `cloneKeyInstructions` is important for source atom remapping behavior in key-instruction debug mode.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CodeExtractorTest.cpp`

- Purpose: validates outlining/extraction of code regions into helper functions, focusing on exits/PHIs, input-output discovery, return-vs-output conventions, EH/invoke cases, assumption cache invalidation, aggregate argument packing, dedicated alloca blocks, address-space handling, and debug-info relocation.
- Important symbols:
  - `CodeExtractor`, `CodeExtractorAnalysisCache`.
  - helpers `getBlockByName`, `getInstByName`.
  - APIs/features exercised: `isEligible`, `extractCodeRegion`, `findAllocas`, `findInputsOutputs`, `excludeArgFromAggregate`, `verifyAssumptionCache`.
- Dependencies/configuration: uses `AssumptionCache`, verifier, IR parser/reader, debug metadata/records, and many constructor options on `CodeExtractor` (`AggregateArgs`, `AllowVarargs`, `AllowAlloca`, `ArgsInZeroAddressSpace`, `VoidReturnWithSingleOutput`, custom `AllocaBlock`).
- Integration role:
  - documents how extracted functions model exits via `.exitStub` blocks and integer return selectors;
  - shows when outputs become stores to synthetic output args versus direct return values;
  - validates argument aggregation can partially exclude chosen inputs/outputs;
  - covers correctness under EH pads and `invoke` result propagation.
- Risks:
  - tests assume exact stub naming and output ordering, so changes to extraction naming/ordering conventions will break them;
  - several cases verify only structural validity, not call-site ABI details beyond argument counts/types;
  - EH extraction is notoriously fragile; the tests mainly guard against malformed IR/crashes.
- Study notes: `ExitStub`, `InputOutputMonitoring`, and `InputOutputReturnMonitoring` show the core output-contract variants; `PartialAggregateArgs` and `OpenMPAggregateArgs` cover ABI-sensitive aggregate behavior; `ArgsDebugInfo` is the main debug-record relocation test.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CodeLayoutTest.cpp`

- Purpose: tests cache-directed code layout heuristics in `llvm::codelayout`.
- Important symbols:
  - `computeCacheDirectedLayout` overloads.
  - `CDSortConfig::MaxChainSize`.
  - fixture data: `Counts`, `Sizes`, `EdgeCount Edges`, `CallOffsets`.
- Dependencies/configuration: depends only on `CodeLayout.h`, `gmock` matcher `ElementsAreArray`, and standard vectors; no IR involved.
- Integration role: locks down heuristic ordering decisions for small synthetic call/control-flow graphs, especially successor preference, fallthrough preference, hot-chain formation, and effects of chain-size limits.
- Risks:
  - these are algorithmic expectation tests on heuristic output, so tuning the heuristic may require revisiting many “correctness” assertions that are really policy choices;
  - small graphs give focused coverage but may not expose larger-layout stability issues.
- Study notes: `ThreeFunctions` contrasts heavy-edge preference vs fallthrough preference; `HotChain` shows `MaxChainSize` as a behavior knob; `BreakLoop` demonstrates layout sensitivity to block size changes.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/CodeMoverUtilsTest.cpp`

- Purpose: validates `isSafeToMoveBefore` for instructions and whole basic blocks under dominance, post-dominance, operand-use ordering, control-flow equivalence, and memory dependence constraints.
- Important symbols:
  - local `run` helper materializes `DominatorTree`, `PostDominatorTree`, `AliasAnalysis`, `LoopInfo`, `ScalarEvolution`, and `DependenceInfo`.
  - under-test API: `isSafeToMoveBefore`.
- Dependencies/configuration: requires a rich analysis stack from `CodeMoverUtils`, `DependenceAnalysis`, `ScalarEvolutionExpander`, and IR with loops/branches/noalias pointers/calls.
- Integration role: acts as a semantic spec for motion legality:
  - disallows moving PHIs, terminators, operand producers after users, or effectful calls that may throw/sync;
  - checks flow/anti/output/input dependence handling for both straight-line and multi-block cases;
  - recognizes control-flow-equivalent regions where strict dominance is unnecessary.
- Risks:
  - these tests depend on current `DependenceInfo` answers and alias assumptions (`noalias`), so analysis precision changes can flip outcomes;
  - the fixture constructs `AliasAnalysis AA(TLI)` directly, which is intentionally minimal and may not match full optimization pipelines.
- Study notes: `IsSafeToMoveTest1` is the best overview of preconditions; `Test4` shows the control-flow-equivalence escape hatch; `Test5` and `Test6` mirror the same dependency taxonomy in straight-line and CFG-separated forms.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/DebugSSAUpdaterTest.cpp`

- Purpose: validates debug variable live-range reconstruction logic, especially SSA/PHI-style live-ins across merges and loops.
- Important symbols:
  - `DebugVariableAggregate`, `DbgValueRangeTable`, `DbgRangeEntry`.
  - tests: `EmptyPHIRange`, `LoopPHI`, `AllUndefVar`.
- Dependencies/configuration: uses parsed IR with `#dbg_value` records, `DebugProgramInstruction` support, and metadata-rich functions.
- Integration role:
  - confirms conflicting incoming values at a merge suppress a live-in range rather than inventing a PHI-like value;
  - confirms loop live-ins are reconstructed through loop headers/exits;
  - confirms variables defined only by undef/poison debug values produce no ranges.
- Risks:
  - tests reason about range counts rather than full range topology, so some placement regressions could pass if counts stay constant;
  - semantics depend on new debug-record infrastructure, which is still easy to perturb.
- Study notes: `EmptyPHIRange` is the clearest statement of the “conflict means no live-in” rule; `LoopPHI` shows loop-aware propagation; `AllUndefVar` documents that undef-only debug values are treated as absent, not unknown-but-live.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/DebugifyTest.cpp`

- Purpose: checks `debugify`/`check-debugify` behavior in `OriginalDebugInfo` mode when passes drop subprograms, locations, or debug variable records.
- Important symbols:
  - local legacy `FunctionPass`es: `DebugInfoDrop`, `DebugValueDrop`, `DebugInfoDummyAnalysis`.
  - `DebugifyCustomPassManager`, `createDebugifyModulePass`, `createCheckDebugifyModulePass`, `DebugInfoPerPass`.
  - legacy pass registration via `INITIALIZE_PASS_BEGIN/END`.
- Dependencies/configuration: uses legacy pass manager APIs, `Debugify.h`, parsed IR with existing debug metadata, and stderr capture from gtest internals.
- Integration role:
  - verifies the checker emits expected diagnostics for dropped `DISubprogram`, `DILocation`, and `dbg.value/dbg.declare`;
  - ensures a pass preserving debug info yields `PASS`.
- Risks:
  - tests compare substrings in stderr output, so diagnostic wording changes will fail them;
  - uses legacy PM, so it covers a different integration surface than new PM debugify paths.
- Study notes: the three tests partition failures cleanly: structural debug info loss, variable-record loss, and preservation. The custom passes are minimal examples of what the checker is meant to catch.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/FunctionComparatorTest.cpp`

- Purpose: sanity-checks `FunctionComparator` protected API exposure and basic comparison semantics through a trivial derived test harness.
- Important symbols:
  - `TestFunction`: builds a one-block `i8 (ptr)` function that loads, adds a constant, and returns.
  - `TestComparator`: derived wrapper exposing `compare`, `compareSignature`, `cmpBasicBlocks`, `cmpConstants`, `cmpGlobalValues`, `cmpValues`, `cmpOperations`, `cmpTypes`, and primitive comparators.
  - `GlobalNumberState`.
- Dependencies/configuration: uses IRBuilder-based function synthesis instead of textual IR.
- Integration role: confirms the comparator’s protected helpers are callable from subclasses and that their coarse ordering behavior is stable on a simple unequal-constant case.
- Risks:
  - this is shallow API coverage; it does not explore structural-function equivalence beyond a single block;
  - ordering results like `-1` are exact and may be sensitive to comparator policy changes.
- Study notes: useful mainly as an API/derivation reference rather than as semantic coverage of function merging or structural hashing.

## `sources/llvm-project/llvm/unittests/Transforms/Utils/IntegerDivisionTest.cpp`

- Purpose: validates lowering helpers that expand integer division/remainder ops into explicit instruction sequences.
- Important symbols:
  - `expandDivision`, `expandRemainder`.
  - test matrix covers `SDiv`, `UDiv`, `SRem`, `URem` for `i32` and `i64`.
- Dependencies/configuration: uses IRBuilder to synthesize tiny arithmetic functions, then inspects opcode changes after expansion.
- Integration role:
  - confirms original div/rem op is replaced by a sequence beginning with `freeze`;
  - checks the final returned value comes from expected opcode shapes (`Sub` for signed div/rem and remainders, `PHI` for unsigned division quotient).
- Risks:
  - tests assert only leading and result opcodes, not the full expanded CFG/sequence, so internal lowering details may change without detection;
  - no coverage here for wider integer types, vector types, or exceptional edge cases like division by zero semantics beyond the presence of `freeze`.
- Study notes: the repeated 32/64-bit structure shows width-agnostic expectations; `freeze` insertion is the most important semantic marker because it constrains poison/UB handling in the expanded form.
