## `sources/llvm-project/clang/unittests/Format/AlignmentTest.cpp`
Purpose: exhaustive unit coverage for clang-format alignment behavior. `AlignmentTest` derives from `test::FormatTestBase` and uses `verifyFormat`, `verifyNoChange`, `format`, and `EXPECT_EQ` to assert formatting outcomes for many `FormatStyle` combinations.

Important symbols/configuration: the file mainly exercises `FormatStyle` knobs around `AlignConsecutiveMacros`, `AlignConsecutiveAssignments`, `AlignConsecutiveDeclarations`, `AlignConsecutiveBitFields`, `AlignConsecutiveShortCaseStatements`, `AlignArrayOfStructures`, `AlignEscapedNewlines`, `BreakBeforeBinaryOperators`, `PointerAlignment`, `BitFieldColonSpacing`, `UseTab`, `ColumnLimit`, `PackArguments`, `PackParameters`, `BraceWrapping`, `AlignOperands`, `SpacesInAngles`, and `SpacesInParens`. Test groups are organized by feature area: macros, assignments, declarations, enum assignments, compound assignments, bitfields, short `case` labels, line-broken initializers, initializer designated fields, array-of-structures left/right alignment, non-square arrays, preprocessor `#else` alignment, and continued/tab-aligned wrapping.

Dependencies/integration role: depends on `FormatTestBase.h` and therefore the formatter test harness plus GoogleTest macros. Integration-wise this is a regression suite for formatter token alignment logic across C/C++ syntax, comments, macros, braced initializers, lambdas, designated initializers, and preprocessor structure.

Risks: this file shows many historically fragile areas: comments and empty lines splitting alignment groups, escaped newline alignment interacting with macro bodies, nested lambdas/braced initializers moving continuation indentation, array-of-structures crashing or misaligning on non-square input, and known disabled/`FIXME` cases documenting unresolved bugs or unstable behavior. Several tests explicitly guard prior LLVM/GitHub issues.

Study notes: read by feature cluster, not top-to-bottom. The most informative tests are the ones that toggle one field at a time on the same input, because they reveal the formatter’s grouping boundaries and precedence rules. The non-crash tests are especially useful for understanding parser/annotator edge cases beyond pure whitespace policy.

## `sources/llvm-project/clang/unittests/Format/BracesInserterTest.cpp`
Purpose: validates automatic brace insertion when `FormatStyle::InsertBraces` is enabled. `BracesInserterTest` inherits `FormatTestBase` and checks transformation of unbraced control statements into braced forms.

Important symbols/configuration: primary knob is `Style.InsertBraces = true`; some tests also vary `RemoveBracesLLVM`, `ColumnLimit`, `BreakBeforeBraces`, and `BraceWrapping.AfterControlStatement`. Coverage includes `if/else`, `switch`, nested loops, `do/while`, lambdas, preserved `clang-format off/on` regions, comments on condition/body lines, preprocessor branches, macro definitions with escaped newlines, and range-limited formatting via `tooling::Range`.

Dependencies/integration role: depends on `FormatTestBase.h` and GoogleTest infrastructure through the shared harness. The range-based tests show this feature integrates with partial-formatting APIs, not only whole-file formatting.

Risks: insertion around comments, preprocessor conditionals, and partially selected ranges is structurally sensitive; incorrect insertion could change semantics or produce malformed brace layout. The tests also show intentional non-action in some contexts, which implies the inserter must distinguish safe formatting-only rewrites from syntax-sensitive regions.

Study notes: the last test group (`InsertBracesRange`) is the best entry point for understanding selection-scoped behavior. The file also documents how brace insertion composes with brace-wrapping style, so it is useful to compare “semantic insertion” vs “final layout” concerns.

## `sources/llvm-project/clang/unittests/Format/BracesRemoverTest.cpp`
Purpose: regression suite for LLVM-style brace removal when `FormatStyle::RemoveBracesLLVM` is enabled. `BracesRemoverTest` uses formatter round-trips to verify when braces can be safely elided and when they must remain.

Important symbols/configuration: the central switch is `Style.RemoveBracesLLVM = true`; tests later vary `ColumnLimit`, `BreakBeforeBraces`, and `BraceWrapping` to ensure removal still respects final style layout. Inputs cover simple `if/else`, nested `if`/`for`/`while`, `do-while`, lambda bodies, comments that force brace retention, labels, `if consteval`, alternative tokens `<% %>`, macros, preprocessor interleaving, and long wrapped expressions.

Dependencies/integration role: depends on `FormatTestBase.h` and shared formatting test utilities. Functionally, this file tests the semantic cleanup side of clang-format rather than mere whitespace alignment: it is asserting that the formatter rewrites control-flow structure without introducing dangling-`else` ambiguity or losing comment association.

Risks: brace removal is high-risk because it can change parse association, especially with nested conditionals, comments on brace lines, labels, preprocessor blocks, and alternative token braces. The file contains many “keep braces” cases that effectively encode safety heuristics; failures here would be semantic regressions, not just formatting drift.

Study notes: the early comments quote LLVM coding-standard rationale and explain why specific braces must stay. That makes this file a useful map of the remover’s policy boundary: simple single-statement bodies are candidates, but comments, nesting depth, mixed braced/unbraced chains, and ambiguity prevention usually block removal.

## `sources/llvm-project/clang/unittests/Format/CMakeLists.txt`
Purpose: declares the dedicated `FormatTests` unit-test target so formatting tests can build with a smaller dependency surface and faster iteration.

Important symbols/configuration: `add_distinct_clang_unittest(FormatTests ...)` enumerates all test translation units in this suite, including `AlignmentTest.cpp`, `BracesInserterTest.cpp`, `BracesRemoverTest.cpp`, and `CleanupTest.cpp`. Link dependencies are explicitly listed under `CLANG_LIBS` (`clangBasic`, `clangFormat`, `clangLex`, `clangRewrite`, `clangToolingCore`) and `LLVM_COMPONENTS` (`Support`).

Dependencies/integration role: this file is the build-system integration point for the formatter unit-test subset. It defines which sources participate in the target and which Clang/LLVM libraries are needed to compile and link them.

Risks: manifest drift is the main risk here. Missing a new test file or library dependency would silently exclude coverage or break the target. Because it uses a distinct unittest target, build behavior may differ from broader clang test aggregates if this list is not kept synchronized.

Study notes: this file is useful for scoping the formatter test surface quickly. The “few LLVM and Clang dependencies” comment explains why this suite is separated from larger test targets.

## `sources/llvm-project/clang/unittests/Format/CleanupTest.cpp`
Purpose: tests cleanup-oriented formatter utilities beyond raw whitespace formatting: namespace removal, redundant comma/colon cleanup, include insertion/deletion sorting, and replacement-aware cleanup. Unlike the other files, it includes formatter APIs directly and defines local helper fixtures.

Important symbols/configuration: `CleanupTest` wraps `format::cleanup`, `applyAllReplacements`, and offset-to-range helpers. `CleanUpReplacementsTest` extends `tooling::ReplacementTest` and adds helpers for synthetic `tooling::Replacement` creation (`createReplacement`, `createInsertion`, `createDeletion`), `cleanupAroundReplacements`, `formatReplacements`, and source offset calculation via `RewriterTestContext`. The tests exercise `getLLVMStyle()` and `getGoogleStyle(...)`, plus `BraceWrapping.AfterNamespace` for namespace cleanup cases.

Dependencies/integration role: directly depends on `clang/Format/Format.h`, `clang/Tooling/Core/Replacement.h`, the local `../Tooling/ReplacementTest.h`, and `gtest/gtest.h`. It sits closer to the formatting/cleanup API boundary than the `FormatTestBase`-driven files, validating post-edit cleanup and replacement pipelines used by tooling and refactoring flows.

Risks: cleanup is range-sensitive. Multiple tests confirm that edits should only affect touched regions and that syntax errors or unaffected ranges must limit cleanup scope. Known `FIXME` expectations document unresolved behavior around trailing commas in braces. Include insertion/deletion also has ordering and grouping risk because style-specific header blocks must remain stable after synthetic replacements.

Study notes: this file is best read in two halves. The first fixture (`CleanupTest`) covers AST/token cleanup behaviors on raw code strings; the second (`CleanUpReplacementsTest`) covers tooling integration after explicit replacements. The replacement tests are especially relevant if studying how clang-format composes with automated code modifications rather than standalone formatting.
