## `sources/llvm-project/llvm/unittests/Frontend/OpenMPParsingTest.cpp`
- Purpose: unit-tests string/enumeration parsing helpers in `llvm/Frontend/OpenMP/OMPConstants.h`, especially directive/clause name lookup and version-gated legality checks.
- Important symbols: `getOpenMPDirectiveKind`, `getOpenMPDirectiveName`, `getOpenMPClauseKind`, `getOpenMPClauseName`, `isAllowedClauseForDirective`, `getOrderKind`, `getProcBindKind`, `getScheduleKind`, plus enum values like `OMPD_for`, `OMPC_schedule`, `OMP_ORDER_concurrent`.
- Dependencies: only OpenMP frontend constants/parsers and `gtest`; this is a narrow API contract test, not a parser integration test.
- Integration role: guards the string tables and spec-version behavior that frontend code likely uses when decoding pragma text or semantic metadata.
- Risks: coverage is intentionally selective; only a few directives/clauses are checked, and version handling is exercised only for `order` on `for` across 3.0/4.5/5.0/5.1.
- Study notes: `FallbackVersion` is used for reverse name lookup, and unknown inputs are expected to round-trip to `"unknown"` rather than error.

## `sources/llvm-project/llvm/unittests/Frontend/PropertySetRegistryTest.cpp`
- Purpose: validates JSON serialization/deserialization for `PropertySetRegistry` in the offloading frontend support layer.
- Important symbols: `PropertySetRegistry`, `ByteArray`, `writePropertiesToJSON`, `readPropertiesFromJSON`, helper `checkSerialization`.
- Dependencies: `PropertySet.h`, `SmallString/raw_svector_ostream`, `MemoryBuffer`-style buffer handoff, and LLVM `Error` stringification via `toString(...takeError())`.
- Integration role: checks that property sets used by offloading metadata/tooling survive round-trip serialization, including integer properties, byte arrays, empty arrays, and `uint32_t` max values.
- Risks: tests only JSON behavior visible here; no schema versioning, ordering guarantees, or duplicate-key behavior are exercised.
- Study notes: deserialization treats malformed JSON, non-object roots, non-object categories, non-integer/non-string property values, and invalid base64 strings as hard errors.

## `sources/llvm-project/llvm/unittests/FuzzMutate/CMakeLists.txt`
- Purpose: declares the `FuzzMutateTests` unit test target and its link-time LLVM component dependencies.
- Important configuration: `LLVM_LINK_COMPONENTS` includes `AsmParser`, `Core`, `FuzzMutate`, `Support`; test sources are `OperationsTest.cpp`, `ReservoirSamplerTest.cpp`, `StrategiesTest.cpp`, `RandomIRBuilderTest.cpp`.
- Dependencies: this target explicitly needs IR parsing plus the fuzz mutation library itself.
- Integration role: bundles the fuzz-mutation test surface into one unittest binary.
- Risks: component omissions here would fail link/build rather than runtime; the file itself carries no behavioral logic.
- Study notes: this target structure shows the fuzz mutate subsystem is tested primarily at IR construction/mutation level, not through an external fuzzer harness.

## `sources/llvm-project/llvm/unittests/FuzzMutate/OperationsTest.cpp`
- Purpose: exercises low-level operation descriptors and source predicates used by LLVM IR fuzz mutation operations.
- Important symbols: `parseAssembly`, custom `PrintTo` overloads for `Type/BasicBlock/Value/Constant`, gMock matchers `TypesMatch` and `HasType`, and many `llvm::fuzzerop` builders such as `splitBlockDescriptor`, `gepDescriptor`, `extractValueDescriptor`, `insertValueDescriptor`.
- Dependencies: `llvm/FuzzMutate/Operations.h`, `OpDescriptor.h`, IR classes, verifier, asm parser, and gMock-heavy assertions.
- Integration role: validates the operand-selection rules and builder functions that generate legal IR during fuzz mutations. Tests target scalar/vector/int/fp/pointer classification, block splitting semantics, EH/landingpad handling, PHI repair, GEP legality, and struct/array extract/insert indexing.
- Risks: many checks use `verifyModule` as the final oracle, so logical suboptimality may still pass if IR stays valid. Some helpers assert rather than report parse errors.
- Study notes: this file is useful for understanding the mutation DSL. The `SourcePreds[i].matches/generate` protocol is the core abstraction, and the split-block tests document delicate CFG invariants like preserving EH legality and updating PHI incoming edges.

## `sources/llvm-project/llvm/unittests/FuzzMutate/RandomIRBuilderTest.cpp`
- Purpose: tests `RandomIRBuilder` source/sink selection and helper creation routines under tricky IR constraints.
- Important symbols: `RandomIRBuilder`, `findOrCreateSource`, `newSource`, `connectToSink`, `createStackMemory`, `findOrCreateGlobalVariable`, plus descriptors like `shuffleVectorDescriptor`, `insertValueDescriptor`, `gepDescriptor`.
- Dependencies: FuzzMutate random/mutator APIs, LLVM IR parsing/verifier, dominator tree, and randomized loops seeded by `Seed = 5`.
- Integration role: validates that randomized IR construction respects LLVM legality rules: no invalid shuffle masks/sinks, no post-`invoke` unsafe insertions, no `swifterror` misuse, no switch-case corruption, no bad sinking into intrinsics or call operands, and correct domination between chosen sources and sinks.
- Risks: stochastic tests loop a bounded number of times, so they sample behavior rather than exhaustively prove it. They rely heavily on verifier success as the safety check.
- Study notes: several tests encode specific IR hazards the builder must avoid: unsized pointers for GEP, special intrinsic operands (`immarg`, token-like restrictions), orphan blocks, and forbidden addrspaces for AMDGCN-like contexts.

## `sources/llvm-project/llvm/unittests/FuzzMutate/ReservoirSamplerTest.cpp`
- Purpose: validates the random weighted/unweighted sampling helper in `llvm/FuzzMutate/Random.h`.
- Important symbols: `makeSampler`, `Sampler.isEmpty()`, `Sampler.getSelection()`.
- Dependencies: C++ `std::mt19937` and a simple chi-squared style statistical check over repeated runs.
- Integration role: protects the probabilistic primitive used elsewhere by mutation strategies for fair selection among candidates.
- Risks: the uniformity test is probabilistic and may be flaky in principle, though it tolerates up to two out-of-range runs out of three. It only covers equal-weight behavior and a single no-weight case.
- Study notes: the test explicitly documents the expected chi-squared bounds for 10 buckets and 9 degrees of freedom, which clarifies the intended statistical confidence threshold.

## `sources/llvm-project/llvm/unittests/FuzzMutate/StrategiesTest.cpp`
- Purpose: end-to-end validation of multiple IR mutation strategies operating on parsed modules.
- Important symbols: mutator factories `createInjectorMutator` and template `createMutator<Strategy>`, helpers `IterateOnSource` and `mutateAndVerifyModule`, strategies including `InjectorIRStrategy`, `InstDeleterIRStrategy`, `InstModificationIRStrategy`, `InsertFunctionStrategy`, `InsertCFGStrategy`, `InsertPHIStrategy`, `SinkInstructionStrategy`, `ShuffleBlockStrategy`.
- Dependencies: `IRMutator`, `Operations`, `RandomIRBuilder`, LLVM IR verifier, asm parser, fast-math flags, and randomized seeds.
- Integration role: checks strategy-level invariants after repeated mutation: modules remain verifier-clean; mutation can alter flags/predicates/operands; EH pads and special terminators are skipped safely; backend-specific legality like AMDGCN addrspace restrictions is preserved.
- Risks: most assertions are validity-focused rather than checking mutation quality or diversity. The helper mutates the same module repeatedly, so stateful interactions across iterations are part of the tested behavior.
- Study notes: this is the best map of the fuzz mutation subsystem. It shows which instruction properties are intentionally mutable (`nuw`, `nsw`, `exact`, `inbounds`, fast-math, cmp predicates) and which constructs are treated as sensitive (`musttail`, EHPads, token types, special intrinsics, GC/statepoint metadata).

## `sources/llvm-project/llvm/unittests/HTTP/CMakeLists.txt`
- Purpose: defines the `HTTPTests` unittest target.
- Important configuration: source file is `HTTPServerTests.cpp`; linked libraries are `LLVMHTTP` and `LLVMTestingSupport`.
- Dependencies: explicit link to the HTTP subsystem indicates these tests are integration-style rather than header-only API checks.
- Integration role: enables conditionally compiled HTTP client/server tests in the unittest suite.
- Risks: feature availability depends on optional HTTP backends enabled elsewhere; this file alone does not encode those preprocessor gates.
- Study notes: unlike the fuzz mutate CMake, this target uses `target_link_libraries` directly rather than `LLVM_LINK_COMPONENTS`.

## `sources/llvm-project/llvm/unittests/HTTP/HTTPServerTests.cpp`
- Purpose: tests `HTTPServer` availability, route registration, bind/listen behavior, and client/server interaction when `LLVM_ENABLE_HTTPLIB` is enabled; otherwise checks unavailability.
- Important symbols: shared `HTTPResponse Response`, route regex strings, handlers `Handler`, `DelayHandler`, `StreamingHandler`, fixture `HTTPClientServerTest`, custom `StringHTTPResponseHandler`, helper handlers for `streamFile`.
- Dependencies: `llvm/HTTP/HTTPServer.h`, `HTTPClient.h`, thread pool support, `LLVMTestingSupport` error matchers, and optionally `LLVM_ENABLE_CURL` for client/server round trips.
- Integration role: validates both standalone server API contracts and cross-component behavior between LLVM’s HTTP server and client layers, including regex path dispatch, streaming bodies, file streaming, timeout handling, and first-match semantics.
- Risks: tests use real local networking and thread scheduling, so timing-sensitive cases like `ClientTimeout` can be environment-dependent. Temporary-file handlers do not show explicit cleanup on the success path beyond stream usage.
- Study notes: handler signatures vary between reference and by-value `HTTPServerRequest`, indicating the API supports both callable forms. Path matching order is explicitly first-registered wins.

## `sources/llvm-project/llvm/unittests/IR/AbstractCallSiteTest.cpp`
- Purpose: verifies `AbstractCallSite` behavior for callback calls, direct calls, and indirect calls.
- Important symbols: helper `parseIR`, `AbstractCallSite`, `getSingleUndroppableUse`, callback metadata `!callback`, APIs like `isCallbackCall`, `isDirectCall`, `isIndirectCall`, `getCallArgOperand`, `getCallArgOperandNo`.
- Dependencies: LLVM IR parser and core IR classes; no verifier use here because the tests focus on use/metadata interpretation.
- Integration role: ensures call-site abstraction can uniformly reason about ordinary calls and callback-style broker calls encoded via metadata.
- Risks: callback coverage is narrow and depends on one metadata shape `{1, -1, true}`; more complex callback signatures are not exercised.
- Study notes: the callback case documents an important semantic: vararg callback metadata can extend callback-visible operands beyond explicitly listed fixed mappings.

## `sources/llvm-project/llvm/unittests/IR/AsmWriterTest.cpp`
- Purpose: regression tests for printing malformed, detached, or partially null IR/debug constructs.
- Important symbols: detached `BinaryOperator`, detached `Argument`, `DIExpression::get`, `CallInst::dropAllReferences`, `InvokeInst` with `OperandBundleDef`, and string checks via `HasSubstr`.
- Dependencies: DWARF constants, debug metadata, IR builder types, and asm writer printing on `raw_string_ostream`.
- Integration role: guards diagnostic/debug-print robustness so the asm writer does not crash when objects are detached or contain null references.
- Risks: expectations are substring-based for some cases, which is good for stability but less strict about full formatting. Tests focus on graceful printing, not semantic correctness.
- Study notes: sentinel text like `<badref>`, `<cannot get addrspace!>`, and `<null operand bundle!>` is part of the observable contract these regressions protect.

## `sources/llvm-project/llvm/unittests/IR/AttributesTest.cpp`
- Purpose: broad validation of LLVM IR attribute APIs, printing, context ownership, C API bridges, and attribute-set/list intersection semantics.
- Important symbols: `Attribute`, `AttributeSet`, `AttributeList`, `AttrBuilder`, `AttributeMask`, `ConstantRange`, `DenormalFPEnv`, C API entry points like `LLVMCreateConstantRangeAttribute` and `LLVMCreateDenormalFPEnvAttribute`, and many `intersectWith` tests.
- Dependencies: core IR attribute machinery, asm parser, LLVM C bindings, floating-point mode support, and a large set of attribute kinds including enum, int, type, range, memory, capture, and ABI-sensitive attrs.
- Integration role: this is a contract test for both C++ and C-facing attribute manipulation. It covers uniquing, ordering, add/remove behavior, string rendering, call-site attribute queries, and nuanced merge/intersection rules.
- Risks: the file is dense and behavior-heavy; failures can come from subtle spec changes. Some tests rely on exact `getNumAttrSets()` counts, which can be brittle if internal representation changes.
- Study notes: the intersection tests are especially informative. They distinguish attrs that intersect via logical-and, min, or custom logic, and they encode must-preserve incompatibilities such as `AlwaysInline` or `ByVal`/alignment combinations.

## `sources/llvm-project/llvm/unittests/IR/BasicBlockDbgInfoTest.cpp`
- Purpose: extensive regression and behavioral tests for `BasicBlock` debug-info handling using the newer `DbgMarker`/`DbgRecord`/`DbgVariableRecord` model.
- Important symbols: `parseIR`, `Instruction::hasDbgRecords`, `getDbgRecordRange`, `moveAfter`, `moveBefore`, `moveBeforePreserving`, `splitBasicBlockBefore`, `splitBasicBlock`, `getTrailingDbgRecords`, `splice`, `insertDbgRecordBefore/After`, `getDbgReinsertionPosition`, `reinsertInstInDbgRecords`, iterator head/tail bits.
- Dependencies: LLVM IR debug info APIs, parser, verifier, `IRBuilder`, and many synthetic IR snippets with `llvm.dbg.value` or `#dbg_value`.
- Integration role: this is the main executable specification for how debug records should move when instructions are inserted, removed, spliced, split, or reordered. It protects semantics that older `dbg.value`-based reasoning used to imply.
- Risks: behavior depends on subtle iterator metadata bits and marker ownership; this is high-complexity, regression-sensitive code. The tests are verbose because edge cases are numerous.
- Study notes: the `DbgSpliceTest` fixture is the key reference. It enumerates eight splice cases over head/tail-bit combinations and documents expected transfer/coalescing order of debug records. This file is essential if modifying basic block list/splice logic or debug-info lowering.

## `sources/llvm-project/llvm/unittests/IR/BasicBlockTest.cpp`
- Purpose: tests non-debug `BasicBlock` behaviors such as PHI iteration, instruction ordering caches, splice/erase semantics, and value-name discard interactions.
- Important symbols: `BasicBlock::phis()`, `comesBefore`, `isInstrOrderValid`, `invalidateOrders`, `moveBefore`, `splice`, `erase`, and the `InstrOrderInvalidationTest` fixture.
- Dependencies: core IR classes, asm parser, `IRBuilder`, and verifier-adjacent structural assumptions; includes `Intrinsic::donothing` for ordering-cache tests.
- Integration role: defines observable container/iterator behavior for basic blocks and instruction order caching, which many transforms and analyses rely on.
- Risks: splice tests are structural and assume ilist semantics closely; representation-level changes could invalidate exact expectations. `EXPENSIVE_CHECKS` death test is conditional.
- Study notes: removal/erase intentionally does not invalidate instruction-order caches, while insertion/splice does. The PHI tests also show `phis()` is a filtered range over the leading PHI prefix only.

## `sources/llvm-project/llvm/unittests/IR/CFGBuilder.cpp`
- Purpose: implements and tests a small CFG-construction utility used for IR-related tests.
- Important symbols: `CFGHolder`, `CFGBuilder`, static helpers `ConnectBlocks` and `DisconnectBlocks`, methods `getOrAddBlock`, `connect`, `disconnect`, `buildCFG`, `getNextUpdate`, `applyUpdate`, `dump`.
- Dependencies: IR builder, CFG headers, `SwitchInst`/`UnreachableInst`, `StringMap`, `std::set`, and `LLVM_DEBUG`.
- Integration role: builds synthetic control-flow graphs by representing outgoing edges as `switch` cases, enabling deterministic edge insertion/deletion without deleting basic blocks.
- Risks: edge encoding is deliberately artificial; users must not treat produced IR as representative of optimized frontend IR. `disconnect` assumes named blocks already exist and uses assertions for misuse.
- Study notes: blocks start as `unreachable`; the first outgoing edge turns the terminator into a `switch` with that edge as default. Deleting the final edge restores `unreachable`. The tests at file bottom validate both helper behavior and trivial-copyability of CFG successor iterator/range types.

## `sources/llvm-project/llvm/unittests/IR/CFGBuilder.h`
- Purpose: declares the CFG test utility and lightweight module/function holder.
- Important symbols: `CFGHolder`, `CFGBuilder::Arc`, `CFGBuilder::ActionKind`, `CFGBuilder::Update`, public methods `getOrAddBlock`, `getNextUpdate`, `applyUpdate`, `dump`.
- Dependencies: forward declarations for IR classes, `StringMap`, `StringRef`, `std::optional`, `std::set`, `std::vector`.
- Integration role: provides a reusable interface for tests that need programmatic CFG mutation sequences rather than handwritten IR text.
- Risks: `Arc::operator<` uses `StringRef` tuple ordering, so referenced names must remain valid for the life of the builder; here they come from stored update/arc data, but that lifetime coupling matters.
- Study notes: comments clarify the intended model: every block terminates in `SwitchInst` or `UnreachableInst`, and blocks persist even when all incoming/outgoing arcs are removed.

## `sources/llvm-project/llvm/unittests/IR/CMakeLists.txt`
- Purpose: defines the `IRTests` unittest target and its LLVM component dependencies.
- Important configuration: links `Analysis`, `AsmParser`, `Core`, `Support`, `Passes`, `TargetParser`, `TransformUtils`, `ScalarOpts`; sources include a wide span of IR unit tests plus `CFGBuilder.cpp` and `CoreBindings.cpp`.
- Dependencies: `LLVMTestingSupport` is linked privately in addition to component linkage.
- Integration role: this is the aggregation point for IR-layer unit coverage, including analysis, passes, metadata, verifier, debug info, type system, and C bindings.
- Risks: changes in component linkage can break large portions of the target; the file itself is build wiring, not behavior.
- Study notes: inclusion of `CFGBuilder.cpp` here confirms it is test support code compiled directly into `IRTests`, not a standalone library target.
