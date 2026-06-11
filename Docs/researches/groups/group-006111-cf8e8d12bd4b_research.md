## `sources/llvm-project/clang/unittests/ASTMatchers/Dynamic/ParserTest.cpp`
- Purpose: exercises the dynamic AST matcher parser end to end, from token parsing (`bool`, numbers, strings) through matcher construction, chaining (`.bind`, `.with`), multiline/comment handling, diagnostics, and completion.
- Important symbols: `MockSema` fakes `Parser::Sema` hooks, records matcher invocations in `Matchers`, stores `VariantValue` results and full diagnostic strings, and uses `expectMatcher()` to manufacture distinguishable matcher IDs. Helpers `matchesRange`, `getSingleMatcher`, `ParseWithError`, and `ParseMatcherWithError` keep assertions focused on parser behavior.
- Dependencies: `clang/ASTMatchers/Dynamic/Parser.h`, `Registry.h`, matcher test helpers from `ASTMatchersTest.h`, and gtest. Uses real matcher parsing in `Parser::parseMatcherExpression` plus `VariantMatcher`/`DynTypedMatcher`.
- Integration role: validates parser contracts expected by clang-query style dynamic matcher input, including named values, overload resolution, builder matchers (`mapAnyOf`), completion items, and precise line/column diagnostics.
- Risks: tests hard-code exact diagnostic text and completion formatting, so harmless wording or pretty-printing changes will break them; `lookupMatcherCtor` uses `find()` without safety checks, so malformed test setup would dereference `end()`.
- Study notes: useful entry point for understanding dynamic matcher UX. Follow `Parser::parseExpression`, `Parser::parseMatcherExpression`, and registry builder handling next.

## `sources/llvm-project/clang/unittests/ASTMatchers/Dynamic/RegistryTest.cpp`
- Purpose: validates dynamic matcher registry lookup, runtime matcher construction, overload/polymorphic dispatch, variadic composition, completion generation, node-type reporting, and error reporting.
- Important symbols: `RegistryTest` wraps `Registry::lookupMatcherCtor`, `constructMatcher`, and completion helpers; tests cover no-arg, literal-arg, matcher-arg, overloaded `callee`, builder matcher `mapAnyOf`, `nodeMatcherType`, and value-sensitive matchers like `equals`.
- Dependencies: `Registry.h`, matcher helpers from `ASTMatchersTest.h`, and gtest. Relies on runtime matcher construction via `VariantMatcher` and `ParserValue`.
- Integration role: this is the main unit-level contract test for the dynamic registry layer that the parser and completion engine depend on.
- Risks: many expectations compare exact type strings such as `Matcher<CXXRecordDecl|ObjCInterfaceDecl>`, which makes tests sensitive to printer/type-order changes; coverage is broad but still spot-check based, not exhaustive over registry entries.
- Study notes: read alongside `ParserTest.cpp`; registry behavior explains most parser success/failure cases and completion outputs.

## `sources/llvm-project/clang/unittests/ASTMatchers/Dynamic/VariantValueTest.cpp`
- Purpose: verifies `VariantValue` as the tagged runtime carrier for unsigned, string, boolean, double, matcher, and `ASTNodeKind` payloads.
- Important symbols: tests for `is*`/`get*`, `hasValue`, `getTypeAsString`, implicit bool conversion, matcher type compatibility (`hasTypedMatcher<T>()`), and `setNodeKind`.
- Dependencies: `VariantValue.h`, matcher helpers from `ASTMatchersTest.h`, and gtest.
- Integration role: provides low-level confidence for parser/registry code that shuttle runtime values through `VariantValue`.
- Risks: matcher-type tests assume specific conversion lattice behavior (`Expr` vs `Stmt` vs `Decl`); death test coverage is disabled in some build modes and may miss assertion regressions there.
- Study notes: small but foundational file; inspect `VariantValue` implementation and `VariantMatcher` storage rules after this.

## `sources/llvm-project/clang/unittests/AllClangUnitTests.cpp`
- Purpose: ensures all LLVM targets and related layers are initialized before clang unit tests run.
- Important symbols: anonymous-namespace global `gv` of `RegisterAllLLVMTargets`; constructor calls `InitializeAllTargetInfos`, `InitializeAllTargets`, `InitializeAllTargetMCs`, `InitializeAllAsmPrinters`, and `InitializeAllAsmParsers`.
- Dependencies: `llvm/Support/TargetSelect.h`.
- Integration role: acts as test-process bootstrap, matching `cc1_main` startup so tests do not observe partially initialized target subsystems.
- Risks: relies on dynamic initialization order only within this TU; if test expectations change around target registration timing, failures may be non-obvious.
- Study notes: not logic-heavy, but important when debugging target-dependent unit test flakiness.

## `sources/llvm-project/clang/unittests/Analysis/CFGBackEdgesTest.cpp`
- Purpose: verifies analysis helpers that detect CFG backedges and distinguish structured loops from goto-based/non-structured loops.
- Important symbols: calls `findCFGBackEdges`, `findNonStructuredLoopBackedgeNodes`, and `isBackedgeCFGNode`; uses `BuildCFG` helper and inspects `CFGBlock::getLoopTarget()` and `getTerminatorStmt()`.
- Dependencies: `clang/Analysis/CFGBackEdges.h`, `CFGBuildResult.h`, CFG/AST headers, gmock/gtest.
- Integration role: protects loop-detection behavior used by higher-level CFG/dataflow analyses against regressions in unusual control flow like irreducible CFGs or DFS-order artifacts.
- Risks: tests inspect only edge counts and a few block properties, not exact source/target pairs; comments acknowledge search-order dependence for first-found backedges.
- Study notes: pair with the implementation of `findCFGBackEdges` to understand its graph traversal assumptions.

## `sources/llvm-project/clang/unittests/Analysis/CFGBuildResult.h`
- Purpose: provides reusable test scaffolding to build an AST and CFG from code snippets and return structured status/results.
- Important symbols: `BuildResult` status enum, `CFGCallback` matcher callback that calls `CFG::buildCFG`, and template `BuildCFG` wrapper with default compiler args and optional function matcher.
- Dependencies: AST matchers, `clang/Analysis/CFG.h`, `clang/Tooling/Tooling.h`, `ASTUnit`.
- Integration role: shared harness used throughout analysis unit tests; centralizes AST creation, matcher-based function selection, and CFG build options.
- Risks: hard-coded compile args (`-std=c++11`, no delayed template parsing, suppress warnings) may hide language-version-specific behavior; callback keeps only the last matched function’s result.
- Study notes: essential helper for the whole `Analysis` test subtree. If a CFG test behaves oddly, inspect this harness first.

## `sources/llvm-project/clang/unittests/Analysis/CFGDominatorTree.cpp`
- Purpose: tests dominator/post-dominator tree construction and control-dependency computation over CFGs.
- Important symbols: `CFGDomTree`, `CFGPostDomTree`, and `ControlDependencyCalculator`; tests manually identify blocks by iteration order and assert `dominates`/`properlyDominates` relationships.
- Dependencies: `CFGBuildResult.h`, `clang/Analysis/Analyses/Dominators.h`, gtest.
- Integration role: validates core graph-analysis primitives used by dataflow and control-dependence reasoning.
- Risks: block indexing assumptions (`*(cfg->begin() + n)`) are brittle if CFG block ordering changes; one test accidentally uses `Dom.properlyDominates` in postdom assertions, so it does not verify the postdom “properly” variant directly.
- Study notes: useful for learning expected CFG block layouts around `switch` and nested branches.

## `sources/llvm-project/clang/unittests/Analysis/CFGTest.cpp`
- Purpose: broad regression suite for CFG construction, options, iterator utilities, linearity classification, and worklist ordering.
- Important symbols: `CFG::BuildOptions` toggles like `AddStaticInitBranches`, `AddImplicitDtors`, `AssumeReachableDefaultInSwitchStatements`; tests for `CFG::isLinear`, `CFGBlock::ref_iterator`/`rref_iterator`, and `ForwardDataflowWorklist`/`BackwardDataflowWorklist`/`WTODataflowWorklist`.
- Dependencies: CFG, interval partition, `AnalysisDeclContext`, dataflow worklists, tooling, gmock/gtest, `CFGBuildResult.h`.
- Integration role: acts as umbrella regression coverage for CFG APIs consumed by analyses and dataflow frameworks.
- Risks: many assertions depend on current CFG shape and iterator semantics; comments note intentionally strange iterator tests for template instantiation coverage, so maintenance cost is high.
- Study notes: strong reference file for understanding CFG options and worklist ordering guarantees in clang analysis.

## `sources/llvm-project/clang/unittests/Analysis/CMakeLists.txt`
- Purpose: declares the `ClangAnalysisTests` unit-test target and its library/component dependencies, then includes the `FlowSensitive` subdirectory.
- Important symbols/configuration: `add_clang_unittest(ClangAnalysisTests ...)`, source list, `CLANG_LIBS`, `LINK_LIBS`, and `LLVM_COMPONENTS`.
- Dependencies: links against `clangAST`, `clangASTMatchers`, `clangAnalysis`, `clangTooling`, `clangTesting`, `LLVMTestingSupport`, and `FrontendOpenMP`/`Support`.
- Integration role: build-system entrypoint for the non-flowsensitive analysis tests in this subset.
- Risks: missing library updates when new tests are added can cause link-only failures; the target groups many unrelated tests, so dependency churn affects broad rebuild scope.
- Study notes: use this to see which clang/LLVM libraries analysis tests are expected to consume directly.

## `sources/llvm-project/clang/unittests/Analysis/CloneDetectionTest.cpp`
- Purpose: verifies clone-detection grouping and constraint-based filtering over function bodies.
- Important symbols: `CloneDetectionVisitor` feeds each `FunctionDecl` body to `CloneDetector::analyzeCodeBody`; `NoBarFunctionConstraint` uses `CloneConstraint::splitCloneGroups` to exclude clones inside functions whose names start with `"bar"`.
- Dependencies: `clang/Analysis/CloneDetection.h`, `DynamicRecursiveASTVisitor`, `clang::tooling::buildASTFromCode`, gtest.
- Integration role: demonstrates how clone detection is populated and post-filtered by constraint combinators.
- Risks: uses tiny synthetic examples, so it validates grouping/filter plumbing more than clone-quality heuristics; no explicit AST build error checks.
- Study notes: good starting point for the clone detector’s constraint pipeline and custom filtering API.

## `sources/llvm-project/clang/unittests/Analysis/ExprMutationAnalyzerTest.cpp`
- Purpose: very large behavioral suite for `ExprMutationAnalyzer`, covering direct mutation, aliasing, call/constructor/operator effects, templates, smart pointers, lambda captures, range-for, unevaluated contexts, and pointee mutation.
- Important symbols: helper builders `buildASTFromCode*`, matcher helpers `declRefTo` and `withEnclosingCompound`, query helpers `isMutated`, `mutatedBy`, `isPointeeMutated`, and numerous parameterized tests for assignment/inc-dec operators. Embedded mock `std::move`/`std::forward` definitions support semantic edge cases without external headers.
- Dependencies: `clang/Analysis/Analyses/ExprMutationAnalyzer.h`, ASTMatchers, tooling, gmock/gtest, delayed-template-parsing toggles, RTTI toggles, and warning suppression args.
- Integration role: primary regression net for mutation inference used by refactoring/static-analysis code. It exercises both declaration mutation and pointee mutation APIs across realistic C++ constructs.
- Risks: the suite is specification-heavy and string-based (`printPretty` output via `mutatedBy`), so formatting changes can break tests; many template-dependent cases intentionally treat uncertainty as mutation, which is conservative but may obscure false-positive tradeoffs.
- Study notes: this file is effectively executable documentation for the analyzer’s semantics. Follow the helper functions first, then sample representative sections: assignments, forwarding/move, unresolved calls, and pointee mutation.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/ASTOpsTest.cpp`
- Purpose: regression tests for AST utility helpers in the flow-sensitive framework, especially initializer-list handling and referenced-declaration collection.
- Important symbols: `RecordInitListHelper`, `getReferencedDecls`, and `test::findValueDecl`; tests cover empty union init lists, union field references, local-vs-param/static filtering, and lambda-captured parameters.
- Dependencies: `clang/Analysis/FlowSensitive/ASTOps.h`, AST matchers, tooling, gmock/gtest, local `TestingSupport.h`.
- Integration role: protects AST extraction utilities that analyses rely on before CFG/dataflow phases.
- Risks: focused on prior crash/bug repros, so coverage is narrow; results depend on precise AST forms for union init lists and lambda lowering.
- Study notes: useful when tracing how the flow-sensitive subsystem identifies referenced locals, fields, and captures from syntax.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/ArenaTest.cpp`
- Purpose: tests the formula/value arena’s interning, simplification, parsing, and object-identity guarantees.
- Important symbols: `Arena` creators like `makeAtomValue`, `makeTopValue`, `makeAnd`, `makeOr`, `makeNot`, `makeImplies`, `makeEquals`, `makeBoolValue`, and `parseFormula`.
- Dependencies: `Arena.h`, LLVM scoped printer/error matchers, gmock/gtest.
- Integration role: validates the canonicalization layer underneath flow conditions and symbolic boolean values.
- Risks: tests assume commutativity-based interning for `And`/`Or`/`Equals`; if representation policy changes, many pointer-identity checks break.
- Study notes: read with `FormulaTest.cpp` and `DataflowAnalysisContextTest.cpp` to understand symbolic logic handling end to end.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/CFGMatchSwitchTest.cpp`
- Purpose: verifies `CFGMatchSwitch` dispatch over CFG elements with AST matcher-based cases.
- Important symbols: `CFGElementMatches` state, `buildCFGMatchSwitch()` using `CFGMatchSwitchBuilder`, `CaseOfCFGStmt<DeclStmt>`, `CaseOfCFGInit<CXXCtorInitializer>`, and `applySwitchToCode()` test harness that builds a CFG with `AddInitializers = true`.
- Dependencies: `CFGMatchSwitch.h`, AST/CFG/tooling headers, gtest.
- Integration role: confirms the framework can match both statement elements and constructor-initializer elements inside CFG traversal.
- Risks: helper assumes a single non-entry/non-exit CFG block, so it only covers sequential control flow; more complex CFG layouts are intentionally excluded.
- Study notes: compact example of how matcher-driven CFG element dispatch is meant to be consumed in dataflow analyses.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/CMakeLists.txt`
- Purpose: defines the `ClangAnalysisFlowSensitiveTests` target and its source/link dependencies.
- Important symbols/configuration: `add_clang_unittest(ClangAnalysisFlowSensitiveTests ...)`, large source list, `CLANG_LIBS` including `clangAnalysisFlowSensitive` and `clangAnalysisFlowSensitiveModels`, plus LLVM testing libs/components.
- Dependencies: core AST/analysis/tooling libs, `LLVMTestingAnnotations`, `LLVMTestingSupport`, `Support`, and `FrontendOpenMP`.
- Integration role: build entrypoint for the dedicated flow-sensitive test suite.
- Risks: wide target scope means link/dependency mistakes surface late and affect many tests; explicit source listing requires manual upkeep.
- Study notes: useful for mapping which tests live in the flow-sensitive suite versus the parent `Analysis` suite.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/CachedConstAccessorsLatticeTest.cpp`
- Purpose: tests the lattice that caches modeled results of const accessor calls, including cache hits, invalidation, per-object separation, and join semantics.
- Important symbols: `CachedConstAccessorsLattice<NoopLattice>`, `getOrCreateConstMethodReturnValue`, `getOrCreateConstMethodReturnStorageLocation`, `clearConstMethodReturn*`, and `join`.
- Dependencies: cached-accessor lattice headers, dataflow context/environment/value/location types, watched-literals solver, `clang::TestAST`, AST matchers, gmock/gtest.
- Integration role: guards a performance/precision mechanism that lets analyses reuse symbolic results for repeated const method calls on the same object.
- Risks: tests construct synthetic `RecordStorageLocation`s directly rather than through full environment modeling; join behavior is checked mostly by pointer inequality/equality, not semantic equivalence.
- Study notes: important for understanding how object-sensitive memoization works in the flow-sensitive environment.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/ChromiumCheckModelTest.cpp`
- Purpose: validates that the Chromium CHECK-family model refines the flow condition after successful checks, and ignores unrelated lookalike APIs.
- Important symbols: embedded `ChromiumCheckHeader` macro model, `OtherCheckHeader` negative control, `ModelAdaptorAnalysis<Model>`, and `runDataflow()` harness built on `checkDataflow`.
- Dependencies: `Models/ChromiumCheckModel.h`, local `TestingSupport.h`, CFG/dataflow headers, AST matchers, LLVM error helpers, gmock/gtest.
- Integration role: regression test for a domain-specific flow-sensitive model that injects boolean facts from Chromium logging macros into the analysis environment.
- Risks: correctness depends on the handwritten virtual header matching the real macro/API expansion shape closely enough; only success-path implication is tested, not diagnostic or stream-side nuances.
- Study notes: concise example of plugging a model into the generic dataflow framework and verifying inferred environment facts at annotations.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/DataflowAnalysisContextTest.cpp`
- Purpose: exercises `DataflowAnalysisContext` logic for formula equivalence, flow-condition implication/consistency, invariant handling, token forking/joining, and exported logical context.
- Important symbols: `flowConditionImplies`, `flowConditionAllows`, `addFlowConditionConstraint`, `addInvariant`, `forkFlowCondition`, `joinFlowConditions`, `equivalentFormulas`, and `exportLogicalContext`.
- Dependencies: `DataflowAnalysisContext.h`, `WatchedLiteralsSolver.h`, gmock/gtest.
- Integration role: validates the core symbolic reasoning services shared by all flow-sensitive analyses.
- Risks: semantics are solver-backed, so changes in solver normalization or exported-context format could affect many tests; exported-context tests check token-set reachability, not serialized formula details.
- Study notes: read this before digging into `Environment` or transfer functions; it defines the logical substrate analyses rely on.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/DataflowEnvironmentTest.cpp`
- Purpose: covers `Environment` behavior around flow conditions, value/storage binding, initialization of globals/fields/`this`, result-object tracking, recursive types, environment joins, and tricky AST wrappers.
- Important symbols: `Environment`, `createValue`, `createObject`, `setValue`, `getValue`, `setStorageLocation`, `join`, `initialize`, `getResultObjectLocation`, `getThisPointeeStorageLocation`; helpers from `TestingSupport.h` inspect modeled fields/values.
- Dependencies: `DataflowEnvironment.h`, dataflow context/value/location headers, AST/tooling/matchers, watched-literals solver, gmock/gtest.
- Integration role: key regression suite for the environment model that analyses mutate as they transfer across CFG elements.
- Risks: many tests are crash repros or shape-specific AST regressions, so behavior is broad but sometimes shallow; several assertions depend on implicit AST wrapper treatment (`ExprWithCleanups`, `CXXDefaultInitExpr`, inherited ctor init).
- Study notes: this is the best file for learning how the environment models declarations, fields, globals, temporaries, and result objects.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/DebugSupportTest.cpp`
- Purpose: tests pretty-printing of symbolic boolean formulas and named atoms for debug output.
- Important symbols: uses `ConstraintContext` helpers to build formulas, then checks `llvm::to_string` or `Formula::print` output for atoms, literals, negation, conjunction, disjunction, implication, equality, and nested expressions.
- Dependencies: `DebugSupport.h`, `Formula.h`, `TestingSupport.h`, LLVM raw output/scoped printer, gmock/gtest.
- Integration role: protects human-facing diagnostics/debug dumps used when inspecting flow-sensitive state.
- Risks: pure string comparisons make tests sensitive to formatting or parenthesization changes even if semantics stay constant.
- Study notes: small file, but handy if you need to interpret solver/debug dumps elsewhere in the suite.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/DeterminismTest.cpp`
- Purpose: regression tests for deterministic flow-condition construction across repeated runs of the same analysis.
- Important symbols: `analyzeAndPrintExitCondition()` builds a `TestAST`, `AdornedCFG`, `NoopAnalysis`, runs `runDataflowAnalysis`, then dumps the exit flow condition from `DataflowAnalysisContext`. Tests stress nested switches and merge-order-sensitive branches.
- Dependencies: local `TestingSupport.h`, dataflow/CFG headers, `WatchedLiteralsSolver`, `TestAST`, LLVM error/raw output utilities, gtest.
- Integration role: guards against nondeterministic symbolic state numbering/order, which can cause flaky tests and unstable analysis performance.
- Risks: determinism is checked by repeated equality of printed conditions, which can miss hidden nondeterminism not reflected in final text; no timing assertions despite the motivating comment.
- Study notes: relevant when debugging flaky flow-sensitive tests or unexplained solver-state churn.

## `sources/llvm-project/clang/unittests/Analysis/FlowSensitive/FormulaTest.cpp`
- Purpose: tests serialization and parsing of compact prefix-style `Formula` encodings.
- Important symbols: `serializeFormula`, `parseFormula`, atoms/literals/unary/binary operators, and atom-map behavior for fresh atom generation.
- Dependencies: `Formula.h`, `Arena.h`, `FormulaSerialization.h`, LLVM error helpers, gmock/gtest.
- Integration role: validates a low-level interchange/debug format used for symbolic formulas.
- Risks: parser tests are tightly coupled to the current compact syntax (`V0`, `T`, `F`, `!`, `|`, `&`, `>`, `=`); malformed-input coverage is good but entirely syntax-level.
- Study notes: complements `ArenaTest.cpp`; together they show both semantic interning and textual representation/parsing of formulas.
