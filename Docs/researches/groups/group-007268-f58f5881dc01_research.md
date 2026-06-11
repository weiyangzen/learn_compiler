## `sources/llvm-project/llvm/unittests/TextAPI/TextStubV4Tests.cpp`
Purpose: gtests for Mach-O TextAPI TBD v4 parsing/writing/equality behavior. It exercises `TextAPIReader::get`, `TextAPIWriter::writeToStream`, `InterfaceFile`, `Target`, `InterfaceFileRef`, symbol classification, multi-document inline libraries, and error reporting.

Important symbols/configuration: the tests cover YAML keys like `targets`, `uuids`, `flags`, `install-name`, version fields, `parent-umbrella`, `allowable-clients`, `reexported-libraries`, `exports`, `reexports`, and `undefineds`. They also validate platform/arch normalization (`maccatalyst`, simulators, `bridgeos`, `xros`), Swift ABI version parsing, `not_for_dyld_shared_cache`, and `SkipUnknownTriples`.

Dependencies/integration: relies on `TextStubHelpers.h` helpers like `ExportedSymbol` and `stripWhitespace`, plus `llvm::MachO` enums and `gtest`. Integration-wise, this is the contract suite for the v4 text stub reader/writer and `InterfaceFile` semantic equality across v3/v4.

Risks: tests are string-literal golden tests, so formatting/output policy changes can break them even when semantics are unchanged. Some expectations encode canonicalization rules such as min supported deployment/platform aliasing and weak/reexported symbol treatment; those are sensitive ABI-facing behaviors.

Study notes: pay attention to the distinction between `isWeakDefined` and `isWeakReferenced`, and to how multi-document files store the outer file as umbrella metadata plus nested `documents()`. The `SkipUnknown*` cases are valuable for understanding filtering semantics across targets, metadata, and symbol target lists.

## `sources/llvm-project/llvm/unittests/TextAPI/TextStubV5Tests.cpp`
Purpose: validates JSON-based TBD v5 read/write/merge/extract/remove/inline behavior. This is the main coverage for richer v5 concepts such as `target_info`, `min_deployment`, `rpaths`, text vs data symbol partitions, and inlined `libraries`.

Important symbols/configuration: tests cover `tapi_tbd_version`, `main_library`, `libraries`, `flags`, `install_names`, current/compatibility versions, `swift_abi`, `allowable_clients`, `reexported_libraries`, exported/reexported/undefined symbol sections, ObjC symbol encodings, `sim_support`, `not_for_dyld_shared_cache`, RISCV target parsing, and unknown-target skipping. They also assert canonical min deployment rewriting for unsupported target/OS combinations.

Dependencies/integration: uses the same `InterfaceFile`/`TextAPIReader`/`TextAPIWriter` stack as v4, but exercises v5-specific JSON schema and `InterfaceFile` transforms like `merge`, `extract`, `remove`, and `inlineLibrary`. The tests compare semantic equality after round-tripping rather than raw string identity in many cases, which better matches integration behavior.

Risks: v5 semantics include normalization that is not obvious from input text, especially deployment version clamping/defaulting and target/platform canonicalization. Because symbols are split into `data`/`text` buckets and ObjC kinds, regressions can silently affect ABI classification rather than only syntax.

Study notes: `ReadFile` is the densest single test; it shows how v5 JSON maps onto `InterfaceFile` state. `MergeIF`, `ExtractIF`, and `RemoveIF` document the expected behavior of set-like operations over targets while preserving metadata and pruning target-specific symbols/rpaths.

## `sources/llvm-project/llvm/unittests/Transforms/CMakeLists.txt`
Purpose: top-level unit-test aggregation for LLVM transform-related test directories.

Important configuration: it adds subdirectories for `Coroutines`, `Instrumentation`, `IPO`, `Scalar`, `Utils`, and `Vectorize`. No per-target flags are present here.

Dependencies/integration: this file is purely build wiring; integration happens by delegating to subdirectory `CMakeLists.txt` files that define concrete unittest binaries.

Risks/study notes: ordering is simple and likely irrelevant semantically, but this file controls discoverability of new test suites. Missing an `add_subdirectory` here would orphan otherwise valid tests from the build.

## `sources/llvm-project/llvm/unittests/Transforms/Coroutines/CMakeLists.txt`
Purpose: defines the coroutine unit test binary.

Important configuration: `LLVM_LINK_COMPONENTS` includes `Analysis`, `AsmParser`, `Core`, `Coroutines`, `Passes`, `Support`, `TargetParser`, and `TransformUtils`; `add_llvm_unittest(CoroTests ExtraRematTest.cpp)` creates the target; `LLVMTestingSupport` is linked privately.

Dependencies/integration: the selected link components match the tested pipeline setup and coroutine split implementation in `ExtraRematTest.cpp`. This is the build boundary between the coroutine transform code and gtest harness.

Risks/study notes: if `ExtraRematTest.cpp` starts depending on additional pass/IR utilities, this component list must stay aligned or link failures will appear. The test target is narrowly scoped to one file.

## `sources/llvm-project/llvm/unittests/Transforms/Coroutines/ExtraRematTest.cpp`
Purpose: tests coroutine splitting rematerialization policy, especially custom “extra rematerializable” instructions.

Important symbols: `ExtraRematTest` builds a full new-pass-manager analysis stack and parses IR snippets; `ExtraMaterializable` classifies extra instructions as rematerializable, including named calls to `should.remat`; `ExtraCustomABI` subclasses `coro::SwitchABI` to inject that policy. Tests compare default `CoroSplitPass`, callback-based `CoroSplitPass`, and custom-ABI-based behavior by searching for `should.remat` in the split `f.resume` function.

Dependencies/integration: depends on `llvm/Transforms/Coroutines/CoroSplit.h`, `ABI.h`, `PassBuilder`, and inline IR parsed by `parseAssemblyString`. Integration role is to pin extension points for coroutine lowering: pass callback injection and custom ABI generation.

Risks: `getCallByName` assumes direct callees (`getCalledFunction()`), so the test only covers direct-call remat cases. The hand-written IR and block-name assertions are fragile if coroutine splitting renames blocks/functions or changes how rematerialized instructions are placed.

Study notes: compare `Text` vs `TextCoroBeginCustomABI`; the only meaningful semantic difference is `llvm.coro.begin` vs `llvm.coro.begin.custom.abi`. The test demonstrates two supported customization layers: policy callback and ABI subclassing.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/AttributorTest.cpp`
Purpose: unit tests for Attributor core utilities and interprocedural reachability reasoning.

Important symbols: `IRPosition::function(..., CallBase*)` call-base context handling, `Attributor::getOrCreateAAFor`, `AAIsDead` vs failed `dyn_cast<AAAlign>`, and `AAInterFnReachability::{canReach,instructionCanReach}`. The reachability test builds a small call graph with internal/public functions and unknown callees, then checks assumed vs final answers around `A.run()`.

Dependencies/integration: uses `AttributorTestBase` for IR parsing, `InformationCache`, `AttributorConfig`, `CallGraphUpdater`, and CGSCC-related analysis infrastructure. These tests exercise Attributor’s attribute factory and fixed-point analysis behavior without running full optimization pipelines.

Risks: the reachability assertions encode nuanced conservative behavior around unknown callees and forward-only reasoning; algorithmic changes may require revisiting expectations. One comment has a typo (“reacahable”), but behavior is clear.

Study notes: the `AAReachabilityTest` is the key reference for how Attributor answers can change from optimistic queries before `run()` to stabilized results after `run()`. It also clarifies that some reachability questions would need broader potential-reachability logic than this AA exposes.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/AttributorTestBase.h`
Purpose: minimal shared test fixture for Attributor tests.

Important symbols/configuration: `AttributorTestBase` owns `LLVMContext` and parsed `Module`, and exposes `parseModule(const char *)` using `parseAssemblyString` plus `EXPECT_TRUE(M)`. It is intentionally small and only supports IR parsing.

Dependencies/integration: includes Attributor, pass-manager, parser, allocator, and call-graph updater headers so tests can build Attributor state on top. It is a local unittest helper, not production code.

Risks/study notes: helper failure mode is gtest assertion-based, not rich diagnostics, so malformed IR in tests gives limited debugging context. The class is a scaffold, not a reusable abstraction beyond these unit tests.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/CMakeLists.txt`
Purpose: defines the IPO unit test binary and its source list.

Important configuration: links `Analysis`, `AsmParser`, `Core`, `IPO`, `Support`, `TargetParser`, and `TransformUtils`; builds `IPOTests` from `LowerTypeTests.cpp`, `WholeProgramDevirt.cpp`, `AttributorTest.cpp`, `FunctionSpecializationTest.cpp`, `ImportIDTableTests.cpp`, and `MergeFunctionsTest.cpp`.

Dependencies/integration: collects multiple IPO-focused test files into one unittest target. The link component list reflects the passes and utilities referenced by those tests.

Risks/study notes: new IPO tests need both source-list inclusion and sufficient link components. This file is the build-level inventory of IPO coverage in this subset.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/FunctionSpecializationTest.cpp`
Purpose: cost-model tests for `FunctionSpecializer` and its `InstCostVisitor`.

Important symbols: helper `removeSSACopy`, fixture `FunctionSpecializationTest`, `getSpecializerFor`, `getCodeSizeSavings`, and `getLatencySavings`. The tests drive savings estimation for specialization of arguments through `switch`, conditional branches, `select`, miscellaneous IR (`icmp`, `zext`, `gep`, `freeze`, intrinsic calls), PHIs, and binary operators.

Dependencies/integration: depends on a large analysis stack (`TTI`, `TLI`, `BFI`, `BPI`, dominators, loop info, assumptions) plus `SCCPSolver` to seed known constants. Integration role is to freeze the heuristics that the function-specialization pass uses when deciding whether constant-propagation-driven clones are worthwhile.

Risks: cost-model tests are inherently target-analysis-sensitive; changes in `TargetTransformInfo` or block frequency computation can alter expected costs. The manual accumulation in `KnownConstants` means the test’s latency baseline only covers instructions marked by the test helper.

Study notes: the file is best read as a catalog of what the visitor considers simplifiable when one argument becomes constant. `PhiNode` is especially important because it separates direct savings from “pending PHI” savings.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/ImportIDTableTests.cpp`
Purpose: direct unit tests for `FunctionImporter::ImportIDTable`.

Important symbols: `createImportIDs`, `lookup`, and `getImportIDs`; tests also pin the unsigned integer type contract with `static_assert`. Coverage includes uniqueness, duplicate insert reuse, present lookup, and missing lookup.

Dependencies/integration: depends only on `FunctionImport.h`, gtest/gmock, and STL utilities. Integration role is to validate the ID mapping table used by function importing machinery.

Risks/study notes: this is narrow, behavior-level coverage with no serialization or concurrency aspects. The duplicate case makes clear that the table is memoizing `(module,id)` pairs rather than allocating fresh IDs every time.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/LowerTypeTests.cpp`
Purpose: unit tests for helper data structures in `LowerTypeTests` / `lowertypetests`, not for a whole pass pipeline.

Important symbols: `BitSetBuilder`/`BitSetInfo`, `GlobalLayoutBuilder`, and `ByteArrayBuilder`. Tests validate computed bit positions, offsets, alignment logs, contiguous/all-ones detection, fragment ordering, and byte/mask allocation behavior.

Dependencies/integration: depends on `llvm/Transforms/IPO/LowerTypeTests.h` and gtest. These helpers support type metadata lowering and whole-program devirtualization-style layout decisions.

Risks: expected values are very compact and algorithm-specific; refactoring internals while preserving semantics may still change layout choices and break tests. The tests focus on deterministic builder output rather than higher-level pass behavior.

Study notes: `BitSetBuilder` cases document how sparse object offsets get normalized into compact bitsets. `ByteArrayBuilder` is the best place to understand how bit allocations are packed into output bytes and masks.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/MergeFunctionsTest.cpp`
Purpose: verifies positive and negative behavior of `MergeFunctionsPass` at module and function-set entry points.

Important symbols: `MergeFunctionsPass::runOnModule` and `runOnFunctions`. The IR fixtures define two nearly identical internal helper functions; positive tests expect `_slice_add10` and `_slice_add10_alt` to merge, negative tests change the return value in one clone to prevent merging.

Dependencies/integration: depends on `MergeFunctions.h`, parser, `SetVector`, and gtest. Integration role is to pin the public pass helpers’ return values and remapping behavior when identical functions are detected.

Risks: tests do not inspect rewritten IR beyond boolean/result-map outcomes, so they won’t catch subtler semantic issues in merged callsites. They also assume the canonical surviving function is `_slice_add10`.

Study notes: `TrueOutputFunctionsTest` shows the lower-level API shape: a map from original functions to merged replacement. This is useful if studying consumers that want merge results without running a full module pass.

## `sources/llvm-project/llvm/unittests/Transforms/IPO/WholeProgramDevirt.cpp`
Purpose: tests low-level helpers in whole-program devirtualization for choosing vtable bit offsets and encoding return values.

Important symbols: `VTableBits`, `TypeMemberInfo`, `VirtualCallTarget`, `findLowestOffset`, `setBeforeReturnValues`, and `setAfterReturnValues`. The tests mutate target offsets and return values, then verify byte/bit placement and the `Before`/`After` storage buffers.

Dependencies/integration: depends on `WholeProgramDevirt.h`, `ArrayRef`, and gtest. Integration role is narrow but ABI-relevant: these helpers determine how devirtualization metadata is packed into object/vtable bit regions.

Risks: expectations are byte-exact and sensitive to endianness assumptions; the tests explicitly use `IsBigEndian=false` only. Any packing-policy change would be externally significant for generated layouts.

Study notes: `findLowestOffset` demonstrates the distinction between searching before vs after the address point. `setReturnValues` gives concrete examples of bit-level encoding for 1-, 8-, and 16-bit payloads.

## `sources/llvm-project/llvm/unittests/Transforms/Instrumentation/CMakeLists.txt`
Purpose: defines the instrumentation unittest target.

Important configuration: links `Analysis`, `AsmParser`, `Core`, `Instrumentation`, `Passes`, `ProfileData`, and `Support`; builds `InstrumentationTests` from `MemProfUseTest.cpp` and `PGOInstrumentationTest.cpp`; links `LLVMTestingSupport`.

Dependencies/integration: this is the build glue for instrumentation/profile-related tests, especially ones that need pass infrastructure and profile-data libraries.

Risks/study notes: profile-related tests often add dependencies on `ProfileData`; this file already reflects that. Any new instrumentation test that touches other subsystems may need extra link components here.

## `sources/llvm-project/llvm/unittests/Transforms/Instrumentation/MemProfUseTest.cpp`
Purpose: tests MemProf IR call extraction and profile-callsite “undrifting” logic.

Important symbols: `extractCallsFromIR`, `computeUndriftMap`, `MemInfoBlock`, `IndexedMemProfRecord`, `InstrProfWriter`, `IndexedInstrProfReader`, `getHotColdSchema`, and GUID helpers. The tests use debug locations heavily to verify callsite ordering, inline-stack caller/callee attribution, builtin `new` special handling, and remapping between stale profile locations and current IR.

Dependencies/integration: depends on `MemProfUse.h`, `TargetLibraryInfo`, profile-data readers/writers, `MemProf` schemas, gmock matchers, and parsed IR with debug metadata. Integration role is important: these helpers bridge source/IR callsite locations with recorded MemProf data.

Risks: behavior is extremely sensitive to debug-location interpretation, inline attribution, and library-call classification. The tests encode location deltas in “logical source lines” rather than raw IR line numbers, so changes in location normalization can break them.

Study notes: `ExtractDirectCallsFromIRInline` is the clearest explanation of how inline frames become separate caller GUID entries. `ComputeUndriftingMap` is the key ABI-ish/profile-compatibility test: it shows how old profile callsites are matched to edited source locations when callees still align.

## `sources/llvm-project/llvm/unittests/Transforms/Instrumentation/PGOInstrumentationTest.cpp`
Purpose: tests that `PGOInstrumentationGen` works within the new pass manager and invalidates analyses as expected.

Important symbols: generic `MockAnalysisHandleBase`, concrete `MockModuleAnalysisHandle`, and parameterized fixture `PGOInstrumentationGenTest`. The test registers a mock module analysis, requires it in the pipeline, runs `PGOInstrumentationGen`, then checks both the run/invalidate sequence and creation of the raw profile version global (`INSTR_PROF_RAW_VERSION_VAR`).

Dependencies/integration: depends on `PGOInstrumentation.h`, pass-manager APIs, parser, `InstrProf.h`, and gmock sequencing. Integration role is less about profile content and more about pass-manager behavior plus instrumentation side effects on the module.

Risks: it tests a narrow artifact of instrumentation presence, not detailed CFG or counter insertion. The mock invalidation default mirrors pass-manager preservation rules; if preservation contracts change, this test may need coordinated updates.

Study notes: the `MockAnalysisHandleBase` pattern is reusable for other pass invalidation tests. The three IR variants show that generation is expected for modules with function definitions, declarations, or even just globals referencing functions.

## `sources/llvm-project/llvm/unittests/Transforms/Scalar/CMakeLists.txt`
Purpose: defines the scalar optimization unittest target.

Important configuration: links `Analysis`, `AsmParser`, `Core`, `Passes`, `Support`, `ScalarOpts`, and `TransformUtils`; builds `ScalarTests` from `LICMTest.cpp` and `LoopPassManagerTest.cpp`; links `LLVMTestingSupport`. It also applies a GCC 6.x–8.x workaround by suppressing `-Wno-unused-function` for `LoopPassManagerTest.cpp`.

Dependencies/integration: this is build glue for scalar pass unit tests, with an explicit compiler-version conditional.

Risks/study notes: the conditional warning workaround is a portability maintenance point. Any new scalar unittest file added here inherits the same target-wide link component set unless further adjusted.

## `sources/llvm-project/llvm/unittests/Transforms/Scalar/LICMTest.cpp`
Purpose: regression test that LICM hoisting properly invalidates `ScalarEvolution` state.

Important symbols: full pass-manager setup via `PassBuilder`, parsed pipeline string `require<opt-remark-emit>,loop-mssa(licm)`, and explicit `ScalarEvolution` queries before/after running the pipeline. The test hoists an `!invariant.load`, checks the cached SCEV block disposition before hoisting, then verifies the post-LICM result is already correct and unchanged by an extra `SE.forgetValue`.

Dependencies/integration: depends on `ScalarEvolution`, `LICM`, parser, pass manager, and `Succeeded()` testing support. Integration role is to lock down analysis invalidation correctness rather than LICM profitability.

Risks: this test assumes a specific hoisting outcome and exact block placement (`EntryBB.getFirstNonPHIIt()`), so structural LICM changes could break it. It also depends on MemorySSA-enabled LICM via the parsed pipeline.

Study notes: the core invariant is not just that LICM hoists the load, but that `ScalarEvolution` does not keep stale dominance info afterward. This is a good example of analysis/pass interaction testing rather than transform-only testing.
