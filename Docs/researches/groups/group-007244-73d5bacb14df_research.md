## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/WaitingOnGraphTest.cpp`
- Purpose: unit-tests the ORC `WaitingOnGraph` dependency graph, including low-level set/map helpers, super-node building, graph simplification, emission of ready/failed work, failure propagation, and op-stream record/replay.
- Important symbols: `ElementSetTest`, `ContainerElementsMapTest`, `WaitingOnGraphTest`; aliases around `WaitingOnGraph<uintptr_t, uintptr_t>`; helper accessors into internal state (`Defs`, `Deps`, pending SNs, `ElemToSN`); `ExternalStateGetter` models externally ready/failed elements through `Ready` and `Failed`.
- Dependencies: `WaitingOnGraph.h`, `WaitingOnGraphOpReplay.h`, LLVM error test helpers, `gtest`; tests live in `llvm::orc::detail` to reach internals.
- Integration role: validates ORC JIT dependency scheduling semantics, especially coalescing of equal dependency sets, self-dependency elimination, cycle simplification, pending-node merging, failure cascading, and serialized op replay.
- Risks: strong white-box coupling to internal fields (`PendingSNs`, `Defs`, `Deps`) means refactors can break tests without semantic regressions; `uintptr_t` IDs keep tests simple but hide type-specific issues; `EXPECT_EQ(ER2.Failed.size(), 0U)` near the end of `Emit_ZigZag` appears to assert the prior emit, not `ER3`.
- Study notes: read in layers: helper container tests first, then `SuperNodeBuilder`, then `simplify`, then `emit/fail`, then `RecordAndReplay`; `Emit_ReEmit` documents a concrete stale-map bug regression and is especially useful for understanding lifetime invariants.

## `sources/llvm-project/llvm/unittests/ExecutionEngine/Orc/WrapperFunctionUtilsTest.cpp`
- Purpose: tests ORC shared wrapper-function marshalling helpers for synchronous/asynchronous wrapper calls, buffer creation, return decoding, method wrapping, and out-of-band error propagation.
- Important symbols: `WrapperFunctionBuffer`, `WrapperFunctionCall::Create`, `WrapperFunction<...>::call/handle/handleAsync/callAsync`, `makeMethodWrapperHandler`, `ExecutorAddr`, `SPSEmpty`; helper wrappers `voidNoopWrapper`, `addWrapper`, `addMethodWrapper`, async variants, and `failingWrapper`.
- Dependencies: `WrapperFunctionUtils.h`, `FunctionExtras.h` for `unique_function`, LLVM error helpers, `gtest`, `<future>` for async synchronization in tests.
- Integration role: covers the ABI-adjacent RPC-style boundary used by ORC executor/client communication, verifying argument serialization, result transport, and async callback completion.
- Risks: tests validate behavior, not wire-format compatibility in detail; async tests block on `std::future`, so they only cover single-shot success paths; error path coverage is narrow and centered on out-of-band string errors.
- Study notes: compare `handle` vs `handleAsync`; method wrapping is exercised by passing `ExecutorAddr::fromPtr(&AddObj)` into a wrapper that expects `SPSExecutorAddr`.

## `sources/llvm-project/llvm/unittests/FileCheck/CMakeLists.txt`
- Purpose: declares the FileCheck unit test target.
- Important configuration: `LLVM_LINK_COMPONENTS` includes `FileCheck` and `Support`; `add_llvm_unittest(FileCheckTests FileCheckTest.cpp)`; explicit private link to `LLVMTestingSupport`.
- Dependencies: build-system integration through LLVM’s CMake macros and the testing support library.
- Integration role: ensures FileCheck unit tests build against the production `FileCheck` implementation plus internal testing helpers.
- Risks: minimal; changes here mostly affect linkability/component visibility rather than runtime semantics.
- Study notes: useful for identifying which library boundaries the tests intentionally cross.

## `sources/llvm-project/llvm/unittests/FileCheck/FileCheckTest.cpp`
- Purpose: broad white-box and black-box coverage for FileCheck numeric expressions, formatting, variable parsing, substitution, pattern parsing/matching, builtin functions, context scoping, diagnostics, and captured-variable notes.
- Important symbols: helpers `bufferize`, `expectSameErrors`, `expectDiagnosticError`, `expectUndefErrors`, `expectNotFoundError`; `ExpressionFormatParameterisedFixture`; `PatternTester`; extensive use of `ExpressionFormat`, `ExpressionLiteral`, `NumericVariable`, `NumericVariableUse`, `BinaryOperation`, `Pattern`, `FileCheckPatternContext`, `StringSubstitution`, `NumericSubstitution`.
- Dependencies: public `llvm/FileCheck/FileCheck.h`, private `../lib/FileCheck/FileCheckImpl.h`, `Regex`, LLVM error helpers, `gtest`; `SourceMgr` and `MemoryBuffer` are used heavily to preserve source ranges/diagnostics.
- Integration role: acts as the semantic test bed for FileCheck’s expression engine and parser, including version-independent invariants like overflow behavior, implicit-format conflicts, command-line variable definitions, and diagnostic source locations.
- Risks: very broad surface area means failures may be hard to localize; tests are partly white-box through `FileCheckImpl.h`; some comments note current diagnostic quality limitations and reliance on asserts for some invalid hex cases.
- Study notes: the parameterized `ExpressionFormat` fixture is the fastest way to learn format semantics; `PatternTester` encapsulates realistic parsing/matching flows and is the best entry point for understanding how numeric expressions become regexes and runtime evaluations.

## `sources/llvm-project/llvm/unittests/Frontend/CMakeLists.txt`
- Purpose: declares the LLVM frontend unit test target spanning HLSL, OpenACC, and OpenMP frontend helpers.
- Important configuration: `LLVM_LINK_COMPONENTS` pulls in `Analysis`, `BinaryFormat`, `Core`, `FrontendHLSL`, `FrontendOffloading`, `FrontendOpenACC`, `FrontendOpenMP`, `Passes`, `Support`, `TargetParser`, `TransformUtils`; `add_llvm_unittest(LLVMFrontendTests ...)`; generated-table dependencies `acc_gen` and `omp_gen`; links `LLVMTestingSupport`.
- Dependencies: LLVM frontend libraries plus generated OpenACC/OpenMP tables.
- Integration role: centralizes frontend semantic/helper tests into a single test binary, which is a clue that many of these files target library utilities rather than full parser/driver execution.
- Risks: missing a component here can produce link-time failures or silently reduce test coverage if new files are added elsewhere but not listed.
- Study notes: `acc_gen`/`omp_gen` indicate several tested APIs are table-driven/generated.

## `sources/llvm-project/llvm/unittests/Frontend/HLSLBindingTest.cpp`
- Purpose: tests HLSL resource binding bookkeeping, overlap detection, free-range computation, duplicate suppression, and allocation of new bindings.
- Important symbols: `hlsl::BindingInfoBuilder`, `hlsl::BindingInfo`, `BindingSpaces`, `RegisterSpace`, `findAvailableBinding`; matcher `HasSpecificValue`; helper `checkExpectedSpaceAndFreeRanges`.
- Dependencies: `HLSLBinding.h`, `DXILABI.h`, `ArrayRef`, `gmock`, `gtest`; uses DXIL `ResourceClass` values (`SRV`, `UAV`, `CBuffer`, `Sampler`).
- Integration role: validates ABI-relevant register/space layout logic for HLSL resource assignment, including unbounded arrays and `uint32_t` boundary behavior.
- Risks: tests focus on range arithmetic and free-space shape, so internal representation changes may require coordinated updates; exact overlap handling depends on caller-supplied `Cookie`, which is subtle and explicitly tested.
- Study notes: `TestFindAvailable` shows the intended allocation policy most clearly; `TestExactOverlap` and `TestNoOverlapWithDuplicates` explain why `Cookie` exists.

## `sources/llvm-project/llvm/unittests/Frontend/HLSLRootSignatureDumpTest.cpp`
- Purpose: verifies textual dumping/printing of HLSL root-signature structures and flags across descriptor tables, root descriptors, static samplers, root constants, and root flags.
- Important symbols: `DescriptorTableClause`, `DescriptorTable`, `RootDescriptor`, `StaticSampler`, `RootConstants`; `setDefaultFlags`; enums from `llvm::dxbc` and `dxil::ResourceClass`.
- Dependencies: `HLSLRootSignature.h`, `gtest`, LLVM raw stream formatting.
- Integration role: protects stable human-readable serialization of root-signature objects, important for diagnostics, tests, and any tooling that compares dumped forms.
- Risks: string-exact tests are intentionally brittle with respect to formatting changes; they verify pretty-print output, not binary serialization or parsing symmetry.
- Study notes: version-sensitive defaults are covered (`V1_0` vs `V1_1`); this file is good for learning the printed surface syntax expected by users/tests.

## `sources/llvm-project/llvm/unittests/Frontend/OpenACCTest.cpp`
- Purpose: tests OpenACC helper tables for directive/clauses name lookup and clause-per-directive legality checks.
- Important symbols: generated enum values from `ACC.h.inc`; `getOpenACCDirectiveKind/Name`, `getOpenACCClauseKind/Name`, `isAllowedClauseForDirective`; helper `expectAllowedClauses`; `AllClauses` exhaustiveness list.
- Dependencies: `ACC.h.inc`, `ArrayRef`, `SmallSet`, `SmallVector`, `gtest`.
- Integration role: validates the generated OpenACC metadata layer used by parsers/semantic checks to map strings to enums and authorize clause placement by version.
- Risks: `AllClauses` must stay synchronized with generated enums or coverage becomes incomplete; version handling is lightly sampled here (`3` and one invalid `0` case).
- Study notes: the final `AllowedClause` test doubles as a compact specification table for OpenACC 3.x clause applicability.

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPCompositionTest.cpp`
- Purpose: tests OpenMP directive composition/decomposition helpers around leaf constructs, composite/combined classification, and reconstruction of compound directives.
- Important symbols: `getLeafConstructs`, `getLeafConstructsOrSelf`, `getCompoundConstruct`, `getLeafOrCompositeConstructs`, `isLeafConstruct`, `isCompositeConstruct`, `isCombinedConstruct`.
- Dependencies: `OMP.h`, `ArrayRef`, `SmallVector`, `gtest`.
- Integration role: validates static directive taxonomy logic used by higher-level parsing and transformation code that reasons about combined directives.
- Risks: behavior is table-driven and version-sensitive in principle, but tests use fixed expectations without version variation; subtle comments document distinctions like combined vs composite that are easy to regress.
- Study notes: `parallel for simd` vs `for simd` is the key semantic contrast in this file.

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPContextTest.cpp`
- Purpose: tests OpenMP context-trait lookup/roundtripping and variant applicability evaluation against host/device and construct context.
- Important symbols: `OMPContext`, `VariantMatchInfo`, `TraitSet`, `TraitSelector`, `TraitProperty`; helper APIs `getOpenMPContextTrait*`, `isValidTraitSelectorForTraitSet`, `isValidTraitPropertyForTraitSetAndSelector`, `isVariantApplicableInContext`.
- Dependencies: `OMPConstants.h`, `OMPContext.h`, `TargetParser/Triple.h`, generated `OMPKinds.def`, `gtest`.
- Integration role: exercises OpenMP metadirective/declare variant selection logic, including device kind, architecture, vendor, user conditions, and construct nesting counts.
- Risks: tests assert applicability booleans but not ranking/scoring beyond a placeholder `TODO`; repeated-trait semantics are tested, so multiset/count behavior matters.
- Study notes: `ApplicabilityAllTraits` is the most informative section because it mixes target triples, host/device mode, and construct traits in realistic combinations.

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPDecompositionTest.cpp`
- Purpose: extensive semantic tests for decomposing combined/composite OpenMP directives into leaf directives and redistributing clauses according to OpenMP 5.2 rules, plus error reporting for invalid distributions.
- Important symbols: local mock AST layer (`TypeTy`, `ExprTy`, `IdTy`, `ObjectT` specialization), huge alias set for `tomp::clause::*`, `ConstructDecompositionT`, `DirectiveWithClauses`, `StringifyClause`, `stringify` overloads, `red::makeOp`, `OpenMPDecompositionTest`.
- Dependencies: `ClauseT.h`, `ConstructDecompositionT.h`, `OMP.h`, various ADT helpers, `gtest`; relies on template-based TOMP clause model rather than Clang AST.
- Integration role: this is the main executable specification for clause propagation rules such as `private`, `firstprivate`, `lastprivate`, `allocate`, `reduction`, `if`, `linear`, and `nowait`, including fallback insertion of `shared`, `map(tofrom)`, and modifier handling.
- Risks: stringified expectations are dense and policy-heavy, so spec or formatting changes can trigger large updates; one test explicitly notes duplicated `shared` emission as a known imperfection; the helper `Helper` returns no base objects/iter vars, so some aliasing/iterator-specific behaviors are intentionally not exercised.
- Study notes: the file is organized by clause family with standard citations from the spec; read comments before each block, then compare expected directive strings to understand redistribution rules and failure modes.

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPDirectiveNameParserTest.cpp`
- Purpose: tests tokenization and parser-state-machine recognition of OpenMP directive names across versions/languages, including negative cases.
- Important symbols: singleton `getParser()` using `DirectiveNameParser(SourceLanguage::C | SourceLanguage::Fortran)`; helpers `tokenize`, `prepareParamName`, `isEqual`; parameterized fixtures `Tokenize`, `ParseValid`, `ParseInvalid`.
- Dependencies: `DirectiveNameParser.h`, `OMP.h`, ADT sequence helpers, `gtest`, standard stream/token utilities.
- Integration role: validates the parser automaton that consumes directive name tokens incrementally and resolves them to `omp::Directive`.
- Risks: validity is driven by `getOpenMPDirectiveName`, so parser and name tables can potentially regress together; invalid tests are representative, not exhaustive.
- Study notes: `ParseValid` iterates every directive over every supported OpenMP version, making this a useful coverage checkpoint for directive-name table evolution.

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPDirectiveNameTest.cpp`
- Purpose: tests OpenMP directive spelling differences across spec versions, especially 5.2 vs 6.0 underscore/space changes, and reverse lookup with supported version ranges.
- Important symbols: `Expected52()`, `Expected60()`, `VersionTest`, `getOpenMPDirectiveName`, `getOpenMPDirectiveKindAndVersions`.
- Dependencies: `DenseMap`, `OMP.h`, `gtest`.
- Integration role: protects the versioned directive-name mapping layer that frontends/parsers use when accepting or printing OpenMP syntax.
- Risks: coverage is targeted to directives whose spellings changed; unchanged directives are not revalidated here; tests assert version-range properties but not all range edges.
- Study notes: this is the clearest place to see the 5.2-to-6.0 naming migration from spaced forms like `target data` to underscored forms like `target_data`.
