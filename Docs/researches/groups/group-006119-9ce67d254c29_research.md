## `sources/llvm-project/clang/unittests/Format/FormatTestBase.h`

Purpose: shared `gtest` fixture for clang-format unit tests. It centralizes formatting execution, expected-status checks, replacement application, and stability/idempotence assertions so language-specific test files only describe inputs and expected outputs.

Important symbols/configuration:
- `FormatTestBase : testing::Test`: core fixture.
- `StatusCheck`: `SC_ExpectComplete`, `SC_ExpectIncomplete`, `SC_DoNotCheck`; controls assertions on `FormattingAttemptStatus::FormatComplete`.
- `getDefaultStyle()`: defaults to `getLLVMStyle()`, intended for subclass override.
- `format(...)`: runs `reformat`, defaults to whole-file range if none supplied, records `ReplacementCount`, applies `tooling::Replacements`, and asserts success.
- `get*StyleWithColumns(...)`: convenience wrappers for style+column-limit permutations.
- `_verifyFormat(...)`: main oracle. Checks formatted output equals expected, expected text is stable when reformatted again, and for C++ also rechecks under `LK_ObjC` because Objective-C++ is treated as a superset path.
- `_verifyIncompleteFormat`, `_verifyIndependentOfContext`, `_verifyNoChange`, `verifyNoCrash`: targeted helpers.
- Macros `verifyFormat`, `verifyNoChange`, etc. inject `__FILE__`/`__LINE__` into `ScopedTrace` for better failure localization.

Dependencies:
- `FormatTestUtils.h` for `test::messUp`.
- `clang/Format/Format.h` for `FormatStyle`, `reformat`, status types.
- LLVM support/debug APIs and `gtest`.
- `tooling::Range`, `tooling::Replacements`, `applyAllReplacements`.

Integration role:
- This is the test harness layer beneath all formatting tests in this subset. It defines how tests interact with the formatter, how partial-range formatting is modeled, and what invariants every formatter test must satisfy.

Risks:
- `format()` synthesizes a full-file range using `{1, tooling::Range(0, Code.size())}` when `Ranges` is empty; this idiom is compact but easy to misread during maintenance.
- `_verifyFormat` only performs the Objective-C compatibility pass when `Language == LK_Cpp`; language-specific edge cases outside that branch are not cross-validated here.
- Stability checks depend on `messUp()` behavior from another file not shown here; fuzziness/coverage of “messed up” input is external.

Study notes:
- Read this first when interpreting any `verifyFormat(...)` test: it defines what “passing” means.
- `ReplacementCount` is exposed for tests that care how many edits were produced, though no use is shown in this prompt.
- `verifyNoCrash` deliberately skips completeness assertions, making it the right probe for reduced crashers and parser-fragment inputs.

## `sources/llvm-project/clang/unittests/Format/FormatTestCSharp.cpp`

Purpose: regression and behavior test suite for clang-format’s C# mode. It exercises tokenization/parsing-sensitive constructs and style-option interactions specific to `FormatStyle::LK_CSharp`.

Important symbols/configuration:
- `FormatTestCSharp : FormatTestBase`: overrides `getDefaultStyle()` to `getMicrosoftStyle(LK_CSharp)`, so Microsoft formatting is the default baseline.
- Local static `format(...)` overloads: support explicit `(Offset, Length)` range formatting and direct `FormatStyle` use within this file.
- `getStyleWithColumns(unsigned)`: convenience for C# Microsoft style with custom `ColumnLimit`.

Coverage themes visible in tests:
- Core declarations: classes, interfaces, enums, access modifiers, constructors, namespace indentation.
- Strings: normal, verbatim (`@"..."`), interpolated (`$"..."`, `$@"..."`, `@$"..."`), multiline verbatim strings, escaped quotes, string breaking under `BreakStringLiterals`.
- Modern C# operators/syntax: fat arrows, null-conditional `?.`, null-coalescing `??`, null-coalescing assignment `??=`, null-forgiving `!`, default literal, switch expressions, tuple returns, tuple deconstruction/patterns, nullable types.
- Attributes and parameter attributes, including adjacency/wrapping behavior.
- Lambdas/object initializers/array initializers/named arguments/property accessors, including expression-bodied accessors.
- Style toggles: `BreakBeforeBraces`, `SpaceBeforeParens`, `SpaceAfterCStyleCast`, `SpaceBeforeAssignmentOperators`, `AlignOperands`, `AllowShortBlocksOnASingleLine`, `AllowShortFunctionsOnASingleLine`, `NamespaceIndentation`, `BraceWrapping.AfterEnum/AfterClass`, `BreakAfterReturnType`, `IndentWidth`, `ColumnLimit`.
- Incomplete/crasher coverage: `verifyIncompleteFormat(...)`, `verifyNoCrash`, `EXPECT_NE("", format("int where b <"))`.

Dependencies:
- Inherits the generic test harness from `FormatTestBase.h`.
- Relies on `clang::format` style factories: `getMicrosoftStyle`, `getGoogleStyle`, `getLLVMStyle`.
- Uses core formatter APIs via the helper `format` overloads.

Integration role:
- Acts as executable specification for C# support in clang-format. Many tests encode prior bugs or unsupported corners through comments, especially around interpolated/verbatim strings, lambdas, and attribute parsing.
- Confirms that generic style machinery (`FormatStyle`) behaves correctly when interpreted in the C# lexer/parser pipeline.

Risks:
- Several comments note known limitations rather than full support, especially around certain verbatim-string lexer cases and multiline literal handling in `verifyFormat`.
- This file is large and highly example-driven; semantic intent often lives only in test names/comments, so regressions can be hard to localize without understanding the exact syntax family being exercised.
- Some tests assert incomplete formatting or non-empty output rather than exact formatting, which catches crashes/parser failures but leaves output quality less constrained.

Study notes:
- Good entry points for C# formatter behavior are `Attributes`, `CSharpLambdas`, `CSharpPropertyAccessors`, and `CSharpSpaces`; together they cover most parser-sensitive branches.
- Microsoft vs Google vs LLVM style differences are intentionally mixed; do not assume one canonical C# style across the file.
- Partial-range formatting appears in the generic helper but is rarely used here; most tests validate whole-snippet normalization and stability.

## `sources/llvm-project/clang/unittests/Format/FormatTestComments.cpp`

Purpose: exhaustive comment-formatting regression suite spanning C/C++-style line/block comments, documentation comments, preprocessor-adjacent comments, trailing-comment alignment, comment reflow, macros, and textproto/Python-style `#` comments.

Important symbols/configuration:
- Local `getGoogleStyle()` wrapper fixes language to `LK_Cpp`.
- `FormatTestComments : FormatTestBase`: plain harness specialization with default LLVM/C++ behavior from the base.
- Heavy use of ad hoc `FormatStyle` mutation to probe individual knobs:
  - `ColumnLimit`
  - `ReflowComments` (`RCS_Never`, `RCS_IndentOnly`)
  - `CommentPragmas`
  - `PackParameters.BinPack`
  - `AlignTrailingComments.Kind`, `.OverEmptyLines`, `.AlignPPAndNotPP`
  - `IndentPPDirectives`
  - `NamespaceIndentation`
  - `FixNamespaceComments`
  - `SpacesInLineCommentPrefix`
  - `AlignEscapedNewlines`
  - `UseTab`, `TabWidth`
  - `Cpp11BracedListStyle`
- Test families include:
  - Single-line comments: spacing, splitting, alignment, escaped newlines, trailing comment grouping.
  - Block comments: decoration alignment, reflow, indentation preservation, end-marker handling, inline vs standalone behavior.
  - Preprocessor interaction: `#if 0`, macro bodies, directive-adjacent comments, PP/non-PP alignment boundaries.
  - Namespace comment fixes and interaction with trailing comment alignment.
  - Doxygen/Javadoc/TextProto/Python-style comment handling.
  - Crashers and pathological lexer inputs.

Dependencies:
- Same core formatter/test harness as other files.
- Exercises formatter behavior across multiple language modes: C++, Java, JavaScript, TextProto.
- Depends on `FormatStyle`’s richer nested config objects more heavily than the other files.

Integration role:
- This is effectively a behavioral matrix for comment handling across the formatter. Because comments are cross-cutting and interact with lexing, wrapping, alignment, and preprocessor logic, this suite likely guards many shared code paths, not just a comment-only subsystem.
- It also serves as regression coverage for previously reported bugs/crashers (`Bug34236`, `PR53441`, backslash crash, etc.).

Risks:
- The file is extremely broad; tests can fail from unrelated comment/layout engine changes, so it may be noisy during formatter refactors.
- Many assertions depend on exact whitespace and wrapping, making them sensitive to subtle heuristics.
- Some behaviors are intentionally asymmetric or heuristic-driven, e.g. when comments are considered attached to prior vs next token, when reflow stops, and when PP boundaries break alignment groups.
- Language-mode switching inside the same file means a failing test may reflect lexer-language differences rather than comment logic alone.

Study notes:
- For comment engine understanding, track these themes: token attachment, alignment grouping, reflow eligibility, and PP-scope boundaries.
- `SpaceAtLineCommentBegin` is especially valuable for newer configurable prefix-spacing behavior.
- `DontAlignNamespaceComments` and `AlignTrailingCommentsAcrossEmptyLines` show complex interactions between independent formatter options.
- The `#if 0` tests are important for parser robustness: contents are intentionally nonsensical and must be ignored without destabilizing surrounding formatting.
