## `sources/llvm-project/clang/unittests/Format/FormatTestRawStrings.cpp`
- Purpose: exercises `clang::format::reformat` behavior for raw string literals, especially language-aware reformatting of embedded TextProto, C++, and JSON content.
- Important symbols: `FormatTestRawStrings::format()` wraps `reformat`, validates `FormattingAttemptStatus::FormatComplete`, records `ReplacementCount`, and applies replacements; helper style builders configure `RawStringFormats`, `ColumnLimit`, delimiters, enclosing functions, canonical delimiters, and base styles.
- Configuration under test: `FormatStyle::RawStringFormats` fields are the core surface here: `Language`, `Delimiters`, `EnclosingFunctions`, `CanonicalDelimiter`, and `BasedOnStyle`. Tests also cover `parseConfiguration`, `clang-format off/on`, and column-limit-driven breaking.
- Dependencies: public formatting API from `clang/Format/Format.h`, replacement helpers from `ReplacementTest.h`, `FormatTestUtils.h`, LLVM debug/memory support, and `gtest`.
- Integration role: this is a broad regression suite for the raw-string formatting pipeline, verifying interactions between outer C++ formatting and inner-language formatting, delimiter recognition, penalty estimation, argument breaking, and recognized enclosing function hooks.
- Risks and study notes: several tests encode subtle heuristics rather than pure syntax rules, including incomplete-format detection, multiline-argument follow-on breaking, canonical delimiter rewrite safety, and penalty calculations. One inline `TODO` documents a known non-optimizing formatter inconsistency when proto reformatting makes a previously single-line call overflow.

## `sources/llvm-project/clang/unittests/Format/FormatTestSelective.cpp`
- Purpose: validates selective/range-based formatting, where only a requested region should be reformatted while surrounding code remains mostly untouched.
- Important symbols: `FormatTestSelective::format(Code, Offset, Length)` builds a single `tooling::Range`, calls `reformat(Style, ...)`, requires `Status.FormatComplete`, and applies replacements; mutable fixture field `Style` is altered per scenario.
- Configuration under test: many style switches are probed in localized formatting mode, including `ColumnLimit`, `AllowShortIfStatementsOnASingleLine`, `AlignEscapedNewlines`, `UseTab`, `IndentWidth`, `CompactNamespaces`, `NamespaceIndentation`, `FixNamespaceComments`, `IndentPPDirectives`, and JavaScript quote rewriting.
- Dependencies: `FormatTestUtils.h` for style helpers, `clang/Format/Format.h`, LLVM debug support, and `gtest`.
- Integration role: guards the formatter’s “format only what changed” workflow used by editors/IDE integrations, especially line triggering on offsets/newlines, indent propagation, macro handling, comments, brace reindentation, and stopping at scope boundaries.
- Risks and study notes: many assertions encode intentionally imperfect but practical behavior; comments flag possible bugs, especially around formatting adjacent PP lines and scope spillover. This file is useful for understanding the formatter’s region-growth heuristics more than full-file formatting rules.

## `sources/llvm-project/clang/unittests/Format/FormatTestTableGen.cpp`
- Purpose: regression suite for `FormatStyle::LK_TableGen`, covering TableGen syntax-specific wrapping, alignment, and DAG argument formatting.
- Important symbols: static helpers `format(...)` and overloaded `verifyFormat(...)` run full-range formatting, stability checks, and “messed up input” normalization through `test::messUp`.
- Configuration under test: uses `getGoogleStyle(FormatStyle::LK_TableGen)` with a low `ColumnLimit`, then exercises TableGen-specific knobs such as `TableGenBreakInsideDAGArg`, `TableGenBreakingDAGArgOperators`, `AlignConsecutiveTableGenBreakingDAGArgColons`, `AlignConsecutiveTableGenCondOperatorColons`, and `AlignConsecutiveTableGenDefinitionColons`.
- Dependencies: `FormatTestUtils.h`, `clang/Format/Format.h`, LLVM debug support, and `gtest`.
- Integration role: covers language-specific tokenization/formatting for `.td` files, including bang operators, DAG args, paste operator, `def`/`class`/`multiclass`/`defm`/`foreach` constructs, multiline code literals, and alignment features that do not exist in C++.
- Risks and study notes: `test::messUp` does not understand multiline TableGen code literals, so some tests bypass the normal stability helper. The file is a good map of TableGen-specific `FormatStyle` extensions and where syntax-sensitive line breaking is expected.

## `sources/llvm-project/clang/unittests/Format/FormatTestTextProto.cpp`
- Purpose: verifies formatting of TextProto input via `FormatTestBase`, including protobuf text messages, angle-bracket submessages, repeated fields, extensions, comments, and string literal behavior.
- Important symbols: fixture overrides `getDefaultStyle()` to `getTextProtoStyleWithColumns(60)`, so all `verifyFormat` calls inherit a TextProto-oriented style unless explicitly overridden.
- Configuration under test: `AlwaysBreakBeforeMultilineStrings`, `Cpp11BracedListStyle`, and alternate styles like `getGoogleStyle(FormatStyle::LK_TextProto)` appear alongside the default text-proto style.
- Dependencies: `FormatTestBase.h` supplies `verifyFormat`, `verifyNoChange`, and style helpers; `gtest` is pulled transitively through the base.
- Integration role: acts as the main visible spec for TextProto formatting semantics: top-level bin-packing avoidance, message-vs-scalar key spacing, extension syntax `[a.b/c]`, comment normalization, repeated list initializers, and line-breaking rules around nested submessages.
- Risks and study notes: many cases depend on proto-specific grammar disambiguation between `{}`, `<>`, `[]`, strings, comments, and extension keys. Several tests intentionally preserve over-column extension names because alternative breaks are considered worse, which indicates heuristic rather than strict column enforcement.

## `sources/llvm-project/clang/unittests/Format/FormatTestUtils.h`
- Purpose: provides lightweight helpers shared across formatter unit tests, especially a “de-formatting” utility used to generate messy inputs that should normalize back to stable formatted output.
- Important symbols: `test::getGoogleStyle()` defaults to C++ Google style; `test::messUp(StringRef Code, bool HandleHash=true)` removes/reduces whitespace, collapses many newlines into spaces, preserves line comments and optionally preprocessor directives, and compresses repeated spaces.
- Dependencies: `clang/Format/Format.h` and `llvm/ADT/StringRef.h`.
- Integration role: supports stability-style tests throughout the suite by producing syntactically plausible but poorly formatted input without requiring each test file to hand-author broken cases.
- Risks and study notes: `messUp` is intentionally heuristic, not a parser. Comments in this header and in callers note known limitations, especially around Verilog `#` syntax and multiline TableGen code literals. Because it indexes `MessedUp.size() - 1`, it assumes non-empty input.

## `sources/llvm-project/clang/unittests/Format/FormatTestVerilog.cpp`
- Purpose: large language-specific regression suite for Verilog/SystemVerilog formatting.
- Important symbols: fixture inherits `FormatTestBase`, sets default style to `getLLVMStyle(FormatStyle::LK_Verilog)`, and overrides `messUp` to disable hash-handling so Verilog `#` is not mistaken for preprocessor syntax.
- Configuration under test: broad coverage of generic and Verilog-specific options, including `AlignConsecutiveAssignments`, `AlignCompound`, `IndentCaseLabels`, `BitFieldColonSpacing`, `SpacesInContainerLiterals`, `VerilogBreakBetweenInstancePorts`, `SpacesInParens` custom options, `ColumnLimit`, `ContinuationIndentWidth`, and `Cpp11BracedListStyle`.
- Dependencies: `FormatTestBase.h`, `FormatTestUtils.h` transitively, and the formatter’s Verilog lexer/parser support behind `Format.h`.
- Integration role: visible executable spec for how clang-format tokenizes and formats Verilog constructs: assignments, based literals, blocks, case statements, ports, hierarchy declarations, escaped identifiers, assertions, macros, DPI imports/exports, protected regions, string splitting, streaming operators, struct literals, and procedural blocks.
- Risks and study notes: this file encodes many grammar ambiguities where tokens overlap with C++ meanings (`default`, `inside`, `with`, `#`, braces, quotes). Protected pragma blocks are intentionally left untouched. Some tests verify “no crash” behavior, signaling parser edge cases that may be only partially normalized rather than fully pretty-printed.

## `sources/llvm-project/clang/unittests/Format/FormatTokenSourceTest.cpp`
- Purpose: unit-tests the low-level `IndexedTokenSource` abstraction used by the formatter to walk and manipulate token streams.
- Important symbols: fixture `IndexedTokenSourceTest::lex()` builds `TokenList` via `TestLexer`; macros `EXPECT_TOKEN_KIND` and `EXPECT_TOKEN_ID` make token assertions concise. Tests cover `isEOF`, `getNextToken`, `peekNextToken`, `getPreviousToken`, `getPosition`, `setPosition`, and `insertTokens`.
- Dependencies: private formatter header `../../lib/Format/FormatTokenSource.h`, `TestLexer.h`, `clang/Basic/TokenKinds.h`, LLVM bump allocator/memory buffers, and `gtest`.
- Integration role: protects token-stream navigation semantics relied on by higher formatter components, especially EOF handling, rewinding, and temporary insertion of synthetic token sequences.
- Risks and study notes: insertion behavior is order-sensitive and recursive insertion is explicitly tested, so callers likely depend on a stack-like “insert before current cursor” model. This is a useful starting point for understanding formatter token plumbing below the public `reformat` API.

## `sources/llvm-project/clang/unittests/Format/IntegerLiteralSeparatorTest.cpp`
- Purpose: tests formatter support for inserting/removing digit separators in integer literals across multiple languages.
- Important symbols: fixture inherits `FormatTestBase`; tests mutate `FormatStyle::IntegerLiteralSeparator` fields such as `Binary`, `Decimal`, `Hex`, their `MinDigitsInsert` thresholds, and `DecimalMaxDigitsRemove`.
- Configuration under test: language-sensitive separator policy across C++, C#, Java, and JavaScript; also checks `Style.Standard = FormatStyle::LS_Cpp11` to confirm unsupported standards avoid quote insertion.
- Dependencies: `FormatTestBase.h` and formatter style/literal parsing support through `Format.h`.
- Integration role: validates a narrowly scoped transformation pass that must understand numeral bases, suffixes, signs, skip ranges disabled by `clang-format off`, and avoid touching floating-point literals.
- Risks and study notes: tests show separator logic is lexical but nontrivial: it must preserve suffix semantics (`n`, `ull`, units like `ms`), respect partial formatting ranges, and distinguish integer from floating-point tokens. The file is effectively the spec for cross-language separator normalization.

## `sources/llvm-project/clang/unittests/Format/MacroCallReconstructorTest.cpp`
- Purpose: exercises reconstruction of original macro-call structure from expanded token streams and formatted unwrapped lines.
- Important symbols: `Expansion` records both expanded tokens and an `UnexpandedMap` from macro identifier token to original unexpanded `UnwrappedLine`; `Chunk` and `Matcher` provide compact expected-structure builders; `matchesTokens` recursively compares `UnwrappedLine` trees; tests drive `MacroCallReconstructor`.
- Dependencies: private formatter internals `../../lib/Format/Macros.h` and `../../lib/Format/UnwrappedLineParser.h`, plus `TestLexer.h`, LLVM containers, `gmock`, and `gtest`.
- Integration role: validates recovery of macro-call boundaries and child-line nesting after formatting expanded code, which matters when formatter operates on macro-expanded forms but must preserve/source-map original macro invocations.
- Risks and study notes: behavior is highly structural and sensitive to brace nesting, argument ordering, multi-line child blocks, and malformed argument splits. Several tests intentionally cover invalid or awkward expansions to ensure graceful reconstruction rather than correctness only on well-formed macro bodies.

## `sources/llvm-project/clang/unittests/Format/MacroExpanderTest.cpp`
- Purpose: unit-tests `MacroExpander`, including parsing macro definitions, overload resolution by arity, expansion results, and macro-origin metadata attached to produced tokens.
- Important symbols: `MacroExpanderTest::create`, `expand`, and `lexArgs`; nested `MacroAttributes` plus `expectAttributes` verify `FormatToken::MacroCtx` fields: token kind, `MacroRole`, `StartOfExpansion`, `EndOfExpansion`, and `ExpandedFrom`.
- Dependencies: private formatter header `../../lib/Format/Macros.h`, `TestLexer.h`, `clang/Basic/FileManager.h`, LLVM allocators/buffers, and `gtest`.
- Integration role: specifies the formatter’s macro expansion model, not just textual replacement. Metadata checks show downstream formatter stages rely on provenance for distinguishing hidden macro tokens from expanded arguments and for nesting recursive expansions.
- Risks and study notes: invalid definitions are skipped rather than partially accepted. Overload behavior (`A`, `A()`, `A(a)`, `A(a,b)`) is explicitly supported. The macro-context attribute assertions are the most important part to study if debugging formatter behavior around macros.

## `sources/llvm-project/clang/unittests/Format/MatchFilePathTest.cpp`
- Purpose: tests glob-style file path matching used by formatter path-based configuration or filtering logic.
- Important symbols: fixture helper `match(FilePath, Pattern)` directly wraps `matchFilePath`.
- Dependencies: private formatter utility `../../lib/Format/MatchFilePath.h` and `gtest`.
- Integration role: defines expected wildcard semantics for `?`, `*`, bracket classes, negation, ranges, escaping, case sensitivity, path separators, and `**` globstar across full paths rather than generic strings.
- Risks and study notes: many cases are adapted from CPython `fnmatch` tests, but semantics differ in path-aware areas such as slash handling and globstar. The tests make clear that matching is case-sensitive and treats `/` specially outside bracket expressions.

## `sources/llvm-project/clang/unittests/Format/NamespaceEndCommentsFixerTest.cpp`
- Purpose: regression suite for `format::fixNamespaceEndComments`, which inserts, preserves, or repairs trailing namespace end comments.
- Important symbols: fixture helpers `fixNamespaceEndComments(...)` and `isFormatted(...)` call the public fixer and apply replacements over optional ranges. Tests also mutate `FormatStyle` fields like `CompactNamespaces`, `NamespaceMacros`, `Language`, and `ShortNamespaceLines`.
- Dependencies: public `clang/Format/Format.h`, LLVM debug support, and `gtest`.
- Integration role: executable spec for comment synthesis rules across normal namespaces, anonymous namespaces, nested/compact namespaces, namespace-like macros, ObjC mode, semicolon-terminated namespaces, PP conditionals, invalid existing comments, and short-namespace suppression.
- Risks and study notes: this logic is deeply syntax- and context-sensitive. It avoids edits when namespaces are controlled by conditional compilation or macro declarations, and it normalizes names by stripping comments/attributes in declarations. `ShortNamespaceLines` is especially important: whether a namespace needs a closing comment depends on unwrapped-line counting, not raw line count.
