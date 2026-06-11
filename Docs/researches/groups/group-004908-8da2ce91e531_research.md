## `sources/llvm-project/clang/lib/Format/BreakableToken.cpp`
- Purpose: implements token-specific line breaking/reflow for clang-format: string literals, block comments, and grouped line comments. It supplies the concrete behavior used when a token itself protrudes past the column limit.
- Important logic: `getCommentSplit()` and `getStringSplit()` choose split points with encoding/tab awareness and language-specific exclusions; `switchesFormatting()` detects `clang-format on/off`; `mayReflowContent()` blocks reflow for pragmas, bullets, TODO/FIXME-style lines, numbered lists, and escaped continuations.
- Core classes implemented: `BreakableStringLiteral`, `BreakableStringLiteralUsingOperators`, `BreakableComment`, `BreakableBlockComment`, `BreakableLineCommentSection`. Key methods are `getSplit`, `insertBreak`, `compressWhitespace`, `getReflowSplit`, `reflow`, `adaptStartOfLine`, and `updateAfterBroken`.
- Dependencies: `BreakableToken.h`, `ContinuationIndenter.h` for surrounding formatting flow, `FormatStyle`, `WhitespaceManager`, `FormatToken`, `encoding::*` helpers, `llvm::Regex`, `llvm::StringSet`, and debug logging.
- Integration role: this is the “edit executor” for intra-token formatting. `ContinuationIndenter::breakProtrudingToken()` creates these objects and drives them; each implementation converts formatting decisions into `WhitespaceManager` replacements.
- Risks: behavior is heavily heuristic and language-conditional (JavaScript tags, Verilog string joining, Javadoc indentation, comment prefix normalization). Several comments note limitations, especially tabs in compressed whitespace and special-case decoration handling. Small changes can alter many formatter edge cases.

## `sources/llvm-project/clang/lib/Format/BreakableToken.h`
- Purpose: declares the abstract interface for “breakable” tokens and the concrete token families used by clang-format when it must break/reflow within a token instead of only between tokens.
- Important API: `Split` is the central abstraction `(offset, length)` for removable/replaced whitespace. The base class defines measurement (`getRangeLength`, `getRemainingLength`, `getContentStartColumn`), splitting (`getSplit`, `insertBreak`), compression, reflow hooks, start/end adaptation hooks, and post-break updates.
- Key classes/configuration carriers: `BreakableToken` stores `Tok`, `InPPDirective`, `Encoding`, and `Style`; derived classes specialize for plain string literals, operator-concatenated string literals, generic comments, block comments, and line-comment sections.
- Dependencies: `Encoding.h`, `WhitespaceManager.h`, `llvm/ADT/StringSet.h`, plus forward-declared `FormatStyle`, `FormatToken`, `LineState`. The header is interface-heavy and avoids exposing formatter internals beyond needed types.
- Integration role: this is the contract that allows `ContinuationIndenter` to treat very different token kinds uniformly while preserving token-specific formatting rules.
- Risks/study notes: the abstraction is powerful but subtle. Callers must respect the distinction between logical lines inside one token versus across multiple tokens, and between measurement-only methods and mutation methods that enqueue whitespace replacements.

## `sources/llvm-project/clang/lib/Format/CMakeLists.txt`
- Purpose: defines the `clangFormat` library build and formatter-related maintenance targets inside `clang/lib/Format`.
- Build composition: `add_clang_library(clangFormat ...)` includes `BreakableToken.cpp`, `ContinuationIndenter.cpp`, `DefinitionBlockSeparator.cpp`, `WhitespaceManager.cpp`, tokenization/annotation/parsing files, and other format fixers. Linked libraries are `clangBasic`, `clangLex`, `clangToolingCore`, and `clangToolingInclusions`; LLVM component dependency is `support`.
- Tooling targets: `clang-format-check-format` runs `clang-format <file> | diff -u <file> -` over a globbed source/test/doc-related file set. `clang-format-style` regenerates style option docs via `dump_format_style.py`. `clang-format-help` regenerates command help docs via `dump_format_help.py`.
- Dependencies/configuration: doc targets depend on `Format.h`, inclusion style headers, Python, docs tool scripts, and the built `clang-format` binary for help extraction.
- Integration role: this file is the module boundary for the formatting library and encodes local developer workflows for self-format checks and documentation synchronization.
- Risks: `file(GLOB_RECURSE ...)` can make build behavior depend on filesystem contents rather than explicit source lists; the check-format target may be expensive because it expands across library, tool, and unittest trees.

## `sources/llvm-project/clang/lib/Format/ContinuationIndenter.cpp`
- Purpose: implements the main continuation-formatting engine. It decides whether a token stays on the current line or moves to a new line, computes indentation/alignment state, reformats raw strings, and invokes breakable-token logic for comments/strings.
- Important symbols: `ContinuationIndenter`, `RawStringFormatStyleManager`, `IndentationAndAlignment`, `ParenState`, and `LineState`. Helper functions encode many style-specific rules: `getLengthToMatchingParen`, `mustBreakBinaryOperation`, `opensProtoMessageField`, `getRawStringDelimiter`, `getCanonicalRawStringDelimiter`, `getEnclosingFunctionName`.
- Core flow: `getInitialState()` seeds formatting state; `canBreak()` and `mustBreak()` decide legal/mandatory wraps; `addTokenToState()` delegates to `addTokenOnCurrentLine()` or `addTokenOnNewLine()`; `moveState*` functions maintain the paren/fake-paren stack; `handleEndOfLine()` calls `breakProtrudingToken()` or raw-string reformatting when a token itself overflows.
- Token-breaking integration: `createBreakableToken()` chooses `BreakableStringLiteral`, `BreakableStringLiteralUsingOperators`, `BreakableBlockComment`, or `BreakableLineCommentSection`; `breakProtrudingToken()` then measures, splits, compresses whitespace, optionally reflows comment lines, and updates penalties/state.
- Dependencies: `BreakableToken.h`, `FormatInternal.h`, `FormatToken.h`, `WhitespaceManager.h`, `SourceManager`, `OperatorPrecedence`, `TokenKinds`, `FormatStyle`, internal raw-string reformatter (`internal::reformat`), and regex/raw-string format tables.
- Risks: this file is dense policy code with many language/style branches (C++, ObjC, JS/TS, Java, C#, Verilog, Proto, TableGen, preprocessor handling). State interactions between `ParenState` flags (`BreakBeforeParameter`, `NoLineBreak`, `ContainsUnwrappedBuilder`, conditional alignment state, etc.) are a high-regression area. Raw-string delimiter rewriting also has correctness constraints around suffix collisions.

## `sources/llvm-project/clang/lib/Format/ContinuationIndenter.h`
- Purpose: declares the continuation indentation engine and its state structures used during search over formatting possibilities.
- Important declarations: `RawStringFormatStyleManager` maps raw-string delimiters/enclosing functions to `FormatStyle`; `IndentationAndAlignment` distinguishes absolute indentation from the column a line is aligned relative to; `ContinuationIndenter` exposes `getInitialState`, `canBreak`, `mustBreak`, `addTokenToState`, and `getColumnLimit`.
- State model: `ParenState` tracks per-scope alignment and wrap policy such as `Indent`, `LastSpace`, `NestedBlockIndent`, `BreakBeforeClosing*`, `AvoidBinPacking`, ObjC selector alignment, conditional-expression state, operator unindent, and builder-chain state. `LineState` tracks current column, next token, stack of `ParenState`, current string-literal context, and memoization comparison behavior.
- Dependencies: `Encoding.h`, `FormatToken.h`, forward declarations for `AnnotatedLine`, `BreakableToken`, `SourceManager`, `WhitespaceManager`, and LLVM containers/regex via included headers.
- Integration role: this header defines the search-state contract used by the formatter’s line-breaking algorithm; `LineState`/`ParenState` are the key memoizable units for exploring alternative layouts.
- Risks/study notes: numerous packed booleans and ordering operators make comparison semantics important for memoization/pruning. `IgnoreStackForComparison` is an explicit heuristic escape hatch, so optimality is intentionally traded for performance in deep cases.

## `sources/llvm-project/clang/lib/Format/DefinitionBlockSeparator.cpp`
- Purpose: implements a `TokenAnalyzer` pass that inserts or removes blank lines around definition blocks such as functions, classes, structs, unions, enums, namespaces, and some JavaScript functions.
- Main flow: `analyze()` checks `Style.SeparateDefinitionBlocks`, computes affected lines, and calls `separateBlocks()`. The pass uses a local `WhitespaceManager` to queue spacing replacements and then merges generated replacements into the final `tooling::Replacements`.
- Important logic: `LikelyDefinition()` identifies declaration/definition starts using line metadata plus token scans; `HasEnumOnLine()` handles enum cases without reliable scope-opening info; `MayPrecedeDefinition()` treats comments, standalone identifiers/macros, C# attributes, and generic constraints as belonging to a following definition block; `FollowingOtherOpening()` avoids inserting redundant blank lines after other openings or PP conditionals.
- Dependencies: `DefinitionBlockSeparator.h`, `TokenAnalyzer` infrastructure, `AnnotatedLine`, `FormatTokenLexer`, `FormatStyle`, `WhitespaceManager`, `tooling::Replacements`, and token classification helpers like `isClangFormatOn`.
- Integration role: this is a style-enforcement pass orthogonal to token wrapping/indentation. It runs on annotated lines and uses formatter metadata rather than parsing AST-level declarations.
- Risks: definition detection is heuristic, not semantic. Macros, comments, enums with split braces, PP conditionals, and C# attributes receive special handling, indicating known ambiguity. Incorrect classification can add/remove blank lines around non-definitions.

## `sources/llvm-project/clang/lib/Format/DefinitionBlockSeparator.h`
- Purpose: declares the `DefinitionBlockSeparator` analyzer class.
- Important symbols: inherits from `TokenAnalyzer`, overrides `analyze(...)`, and keeps block separation implementation private in `separateBlocks(...)`.
- Dependencies: `TokenAnalyzer.h` and `WhitespaceManager.h`; uses `Environment`, `FormatStyle`, `AnnotatedLine`, `FormatTokenLexer`, and `tooling::Replacements` through the inherited analyzer interface.
- Integration role: plugs block-separation behavior into clang-format’s analyzer pipeline as a distinct pass selected by `Style.SeparateDefinitionBlocks`.
- Risks/study notes: the header is thin; most behavior lives in the `.cpp`. The key point is that this analyzer mutates inter-line whitespace, not intra-line formatting.

## `sources/llvm-project/clang/lib/Format/Encoding.h`
- Purpose: provides small inline helpers for encoding-aware width calculation and escape-sequence parsing used by formatter measurement code.
- Important API: `Encoding` enum (`Encoding_UTF8`, `Encoding_Unknown`), `detectEncoding()`, `columnWidth()`, `columnWidthWithTabs()`, `getCodePointNumBytes()`, `isOctDigit()`, `isHexDigit()`, and `getEscapeSequenceLength()`.
- Dependencies: `clang/Basic/LLVM.h`, `llvm/Support/ConvertUTF.h`, and `llvm/Support/Unicode.h`. The implementation relies on LLVM UTF-8 legality checks and Unicode column-width computation.
- Integration role: this header underpins width-sensitive formatting in comments and strings, especially in `BreakableToken.cpp` and `ContinuationIndenter.cpp`, where split decisions must account for tabs, multibyte code points, and escape sequences.
- Risks: non-UTF-8 encodings are treated as generic 8-bit, so width is byte-count based. The `columnWidth()` comment explicitly notes a limitation for mixed printable/unprintable UTF-8 where additivity may break. Escape-sequence handling is C++-literal-oriented and assumes the input begins at `\`.
