## `sources/llvm-project/clang/unittests/ASTMatchers/ASTMatchersNodeTest.cpp`

Purpose: large parameterized/unit test corpus for Clang AST matcher node APIs. It verifies matcher behavior across declarations, statements, expressions, types, Objective-C, CUDA, fixed-point, and OpenMP constructs, and also checks dynamic matcher support and some AST node identity semantics.

Important symbols/configuration:
- `TEST_P(ASTMatchersTest, ...)` drives most coverage through `TestClangConfig`, so the same matcher is exercised across multiple language modes and targets.
- `TEST(...)` non-parameterized suites cover CUDA, ObjC, OpenMP, and `MatchFinder` APIs where a custom config matrix is not needed.
- `VerifyAncestorHasChildIsEqual<T>` is the main custom callback helper here; it validates `equalsNode` identity matching for `Stmt`, `Decl`, and `Type`.
- `allTestClangConfigs()` builds the config matrix from `clang/Testing/TestLanguage.def`, always adding both `i386-unknown-unknown` and `x86_64-pc-win32-msvc` targets; the Windows target intentionally exercises delayed template parsing behavior.
- Many tests gate on feature predicates such as `isCXX11OrLater()`, `isCXX20OrLater()`, `hasDelayedTemplateParsing()`, and OpenMP version helpers.

Dependencies:
- Relies heavily on helpers from `ASTMatchersTest.h`: `matches`, `notMatches`, `matchesWithCuda`, `matchesWithOpenMP*`, `matchAndVerifyResultTrue`, etc.
- Uses Clang matcher APIs from `clang/ASTMatchers/ASTMatchers.h` and `ASTMatchFinder.h`.
- Direct AST inspection appears in OpenMP tests via `tooling::buildASTFromCodeWithArgs`, `match(...)`, and casts to `OMPTargetUpdateDirective`, `OMPFromClause`, `OMPToClause`, `OMPCountsClause`, `ArraySectionExpr`, `IntegerLiteral`.
- Includes OpenMP AST headers, pretty-printer support, tooling, LLVM host/triple utilities, and gtest.

Integration role:
- Acts as regression coverage for matcher semantics, not just parser behavior. It checks static matcher execution, dynamic matcher registration, target/language-version feature interactions, and edge cases like dependent contexts, deduced types, identity binding, and OpenMP 6 split/counts syntax.
- The tests also document intended matcher distinctions such as `memberExpr` vs `unresolvedMemberExpr`, `castExpr` vs specific cast-node matchers, `usingDecl` vs `usingDirectiveDecl`, and `ompFromClause` vs map clauses.

Risks:
- Coverage is broad but brittle: many tests depend on exact AST shapes, delayed-template-parsing differences, or feature/version switches. Parser or AST normalization changes can trigger many unrelated failures.
- Several `FIXME` comments show known gaps: non-C++ coverage, delayed template parsing, MSVC atomic support, alignof handling, and template/type-as-written limitations.
- The file mixes semantic matcher assertions with direct AST structure assertions; those OpenMP tests are especially sensitive to representation details like `ArraySectionExpr` children and `IntegerLiteral` vs non-literal lengths.
- Config expansion over many language/target pairs can make failures noisy and expensive.

Study notes:
- Good file for learning matcher taxonomy: declarations, statements, expressions, types, `TypeLoc`, and special language extensions are all represented with minimal code snippets.
- The OpenMP tests are the clearest examples of dropping below matcher-only assertions into manual AST node inspection after matching.
- `Finder_DynamicOnlyAcceptsSomeMatchers` and `MatchesDynamic` show the contract for top-level dynamic matchers.
- `IsDerivedFromRecursion` is important for algorithmic behavior: it guards against cycles and exponential traversal in inheritance matching.

## `sources/llvm-project/clang/unittests/ASTMatchers/ASTMatchersTest.h`

Purpose: shared test harness for AST matcher unit tests. It abstracts parsing, matcher execution, callback verification, language/target setup, and convenience wrappers for CUDA, OpenMP, Objective-C, fixed-point, and generic result-verification flows.

Important symbols/configuration:
- `BoundNodesCallback`: lightweight verifier interface used by tests that need to inspect bound nodes or end-of-TU state.
- `VerifyMatch`: `MatchFinder::MatchCallback` adapter that records success and optionally delegates to a `BoundNodesCallback`.
- `matchesConditionally(...)`: core helper. It runs both static `Finder.addMatcher` and dynamic `Finder.addDynamicMatcher`, compares results, injects default compile flags, and reports gtest assertion failures.
- Language-range helpers: `langCxx11OrLater()`, `langCxx14OrLater()`, `langCxx17OrLater()`, `langCxx20OrLater()`, `langCxx23OrLater()`.
- Specialized wrappers: `matchesObjC`, `matchesC`, `matchesWithCuda`, `matchesWithOpenMP*`, `matchesWithFixedpoint`.
- Verification helpers: `matchAndVerifyResultConditionally`, `matchAndVerifyResultTrue/False`.
- `VerifyIdIsBoundTo<T>` checks that a binding exists with the expected type/count/name and validates consistency between typed accessors and raw bound-node map lookup.
- `ASTMatchersTest` fixture adapts the generic helpers to a parameterized `TestClangConfig`.

Dependencies:
- Uses Clang tooling/testing APIs: `runToolOnCodeWithArgs`, `buildASTFromCodeWithArgs`, `newFrontendActionFactory`, `getCommandLineArgsForTesting`, `getFilenameForTesting`, `TestClangConfig`.
- Matcher infrastructure comes from `clang/ASTMatchers/ASTMatchFinder.h`.
- Uses `ASTUnit`, `PCHContainerOperations`, LLVM `ArrayRef`, `Twine`, `SmallString`, and gtest assertions.

Integration role:
- Centralizes almost all matcher-test execution semantics for this test suite. Test files can express expectations in one line while this header handles compiler args, file naming, target choice, dynamic/static parity checking, and alternate execution modes (`runToolOnCodeWithArgs` plus explicit `ASTUnit` matching in verification paths).
- It also encodes performance-oriented test environment policy by defaulting to unknown-unknown targets to avoid expensive full toolchain discovery.

Risks:
- Helper behavior is opinionated: default args force RTTI/exceptions and treat newer C++ features as errors unless explicitly requested. Tests that forget to opt into a needed standard will fail at parse time.
- Static vs dynamic parity is enforced inside `matchesConditionally`; if matcher capabilities intentionally diverge, many tests would need harness changes.
- `VerifyIdIsBoundTo` stores state across matches and checks/reset logic in `onEndOfTranslationUnit` and the destructor; misuse could create subtle lifecycle-dependent failures.
- CUDA/OpenMP wrappers bake in synthetic headers and compiler flags, so they test matcher behavior under this harnessed environment, not under full platform toolchains.

Study notes:
- `matchesConditionally` is the key function to understand first: it defines how almost every matcher assertion in the suite is executed.
- The harness deliberately tests both matcher registration paths: compile-time typed matcher addition and runtime dynamic matcher addition.
- The verification path in `matchAndVerifyResultConditionally` runs the matcher twice, once through `runToolOnCodeWithArgs` and once on an explicit `ASTUnit`; this is useful for catching API-path inconsistencies.
- The fixture methods in `ASTMatchersTest` are thin wrappers over `TestClangConfig`, so behavior differences in parameterized tests come from config-supplied args and filenames, not from per-test custom logic.
