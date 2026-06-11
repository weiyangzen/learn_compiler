## `sources/llvm-project/clang/lib/Format/FormatToken.h`
Purpose: defines clang-format’s core token abstraction. `FormatToken` wraps clang lexer `Token` with formatting metadata, semantic token type, linkage to neighboring tokens, bracket pairing, macro-expansion context, and per-pass decisions.

Important symbols/configuration:
- `TokenType` / `LIST_TOKEN_TYPES`: large semantic classification layer above lexer tokens, spanning C++, ObjC, JS/TS, C#, Verilog, TableGen, macros, and formatter-internal states.
- `MacroRole`, `MacroExpansion`: encode whether a token came from expanded args, unexpanded args, or hidden macro body text; preserves expansion stack and boundaries.
- `FormatToken`: owns whitespace/newline stats, split/indent decisions, fake parens, `MatchingParen`, child lines, and helpers like `opensScope()`, `isPossibleMacro()`, `isFunctionLikeKeyword()`.
- `TokenRole` and `CommaSeparatedList`: extension points for list-specific formatting behavior.
- `AdditionalKeywords`: manually interns context-sensitive / non-C++ keywords for JS, C#, Verilog, TableGen, Qt, Proto, pragmas, etc., and exposes classification helpers.

Dependencies:
- clang lexer/token infrastructure (`IdentifierTable`, `TokenKinds`, `Lexer`, precedence APIs).
- `FormatStyle` for language-sensitive behavior.
- LLVM containers (`SmallVector`, `StringRef`, `unordered_set` via std for keyword sets).

Integration role:
- Central data model used by lexer, annotator, unwrapped-line parser, whitespace manager, macro expander/reconstructor, and fixer passes.
- `AdditionalKeywords` bridges gaps where clang’s lexer does not model target-language keywords the way the formatter needs.

Risks:
- Many bitfields and semantic states are mutable across passes; ordering matters.
- `setType`/`setFinalizedType` interaction with `MacroCtx` can silently ignore reassignment for unexpanded macro args.
- `AdditionalKeywords` is large and manually curated; drift against language evolution is plausible.
- Heuristic helpers like `isPossibleMacro`, `isCppStructuredBinding`, JS/C#/Verilog classifiers can misclassify edge syntax.

Study notes:
- Read this file as the formatter’s semantic token schema.
- `TypeIsFinalized`, `FakeLParens`, `MacroParent`, and `Children` are especially important for downstream formatting behavior.

## `sources/llvm-project/clang/lib/Format/FormatTokenLexer.cpp`
Purpose: implements tokenization from source text into `FormatToken` stream, with formatter-specific postprocessing and language-specific token repair/merging.

Important symbols/configuration:
- `FormatTokenLexer::lex()`: main loop; handles format-on/off regions, language-specific postprocessing, token merging, and line starts.
- Merge helpers: `tryMergePreviousTokens`, `tryMergeNSStringLiteral`, `tryMergeJSPrivateIdentifier`, `tryMergeCSharpStringLiteral`, `tryMergeForEach`, `tryMergeLessLess`, `tryMergeGreaterGreater`, `tryMergeUserDefinedLiteral`, `tryMerge_TMacro`, `tryMergeConflictMarkers`.
- Language-special parsers: `tryParseJSRegexLiteral`, `handleTemplateStrings`, `handleCSharpVerbatimAndInterpolatedStrings`, `handleTableGenMultilineString`, `handleTableGenNumericLikeIdentifier`, `tryParsePythonComment`, `tryParseJavaTextBlock`.
- Verilog-specific raw lexing: `readVerilogProtected`, `readRawTokenVerilogSpecific`.
- `countLeadingWhitespace` and `truncateToken` preserve formatting-relevant whitespace structure.

Dependencies:
- `FormatToken`, `FormatStyle`, `AdditionalKeywords`.
- clang `Lexer`, `SourceManager`, `CharInfo`, `SourceLocation`.
- `llvm::Regex` for one-line format-off and macro block regexes.

Integration role:
- Produces the token stream that later passes annotate and format.
- Encodes style-configured macro/type/template-name knowledge at lex time.
- Normalizes syntax that clang lexer does not natively expose in formatter-friendly form.

Risks:
- Heavy heuristic branching by language; subtle regressions can be cross-language.
- Manual buffer scanning plus `resetLexer()` is correctness-sensitive around offsets.
- Token merging depends on no-whitespace checks; edge whitespace can change semantics.
- Protected Verilog blocks and template strings deliberately bypass deeper parsing, limiting downstream insight.

Study notes:
- The file is effectively a second-stage lexer over clang raw tokens.
- Follow `getNextToken()` first, then `tryMergePreviousTokens()`, then per-language handlers.

## `sources/llvm-project/clang/lib/Format/FormatTokenLexer.h`
Purpose: declares the formatter lexer and its state machine.

Important symbols/configuration:
- `LexerState { NORMAL, TEMPLATE_STRING, TOKEN_STASHED }`: tracks nested JS template parsing and split `<<`/`>>` handling.
- `FormatTokenLexer` constructor takes source context, starting column, `FormatStyle`, encoding, allocator, and identifier table.
- Internal config caches:
  - `Macros` maps configured identifiers to semantic `TokenType`.
  - `MacrosSkippedByRemoveParentheses`, `TemplateNames`, `TypeNames`, `VariableTemplates`.
  - regex members for format-off and macro block begin/end.
  - `VerilogProtectedBlock` flag.
  - static `CSharpAttributeTargets`.

Dependencies:
- `Encoding.h`, `FormatToken.h`, LLVM map/set containers, clang lexer infrastructure.

Integration role:
- Public entrypoint for converting a file into `ArrayRef<FormatToken *>`.
- Exposes `getKeywords()` so later passes can reuse the same `AdditionalKeywords` table.

Risks:
- Interface exposes many language-specific private helpers, reflecting high complexity in one class.
- Stateful members (`StateStack`, `Column`, `FirstInLineIndex`, `FormattingDisabled`) mean reuse assumptions must stay strict.

Study notes:
- Header shows the lexer’s responsibilities clearly: raw lexing, token merging, language repairs, macro/style tagging.

## `sources/llvm-project/clang/lib/Format/FormatTokenSource.h`
Purpose: defines an abstract navigable token-stream interface and two implementations used by parsing/macro workflows.

Important symbols/configuration:
- `FormatTokenSource`: abstract API for `getNextToken`, `getPreviousToken`, `peekNextToken`, `isEOF`, position save/restore, and `insertTokens`.
- `IndexedTokenSource`: array-backed stream with `Jumps` map to splice inserted token sequences into traversal.
- `ScopedMacroState`: temporary wrapper used while parsing macro bodies; synthesizes EOF at logical newline boundaries inside macros.

Dependencies:
- `UnwrappedLineParser.h` for parser-facing token/line types.
- `continuesLineComment()` from `FormatToken.h`.

Integration role:
- Decouples parser logic from concrete token storage.
- `insertTokens()` is key for macro expansion: expanded token streams can be injected without rebuilding the whole token array.
- `ScopedMacroState` preserves preprocessor/macro parsing semantics by ending at newline instead of physical file EOF.

Risks:
- `insertTokens()` requires inserted sequence to end with EOF sentinel; misuse breaks traversal.
- `getPreviousToken()` has caveat after insertion.
- `ScopedMacroState` newline-based EOF detection is heuristic and depends on line-comment continuation logic.

Study notes:
- `IndexedTokenSource` is the practical implementation to understand first.
- The `Jumps` map is the core mechanism that makes stream insertion cheap.

## `sources/llvm-project/clang/lib/Format/IntegerLiteralSeparatorFixer.cpp`
Purpose: rewrites integer literal digit separators according to `FormatStyle.IntegerLiteralSeparator`.

Important symbols/configuration:
- `Base` enum and `getBase()` classify binary/decimal/hex vs other.
- `process()`: selects separator char by language (`'` for C/C++/ObjC with language support, `_` for C#/Java/JS), computes per-base insertion/removal thresholds, lexes raw tokens, and emits `tooling::Replacement`s.
- `CalcMinAndMax` normalizes style thresholds.
- `checkSeparator()` validates current grouping from right to left.
- `format()` either strips separators or reinserts them in configured group sizes.

Dependencies:
- `TokenAnalyzer` ecosystem via header.
- clang raw lexer and `AffectedRangeManager`.
- `FormatStyle` numeric separator settings.

Integration role:
- Post-lex formatting fixer pass, separate from whitespace formatting.
- Honors `clang-format off/on` comments and affected ranges.

Risks:
- Manual trimming of prefixes/suffixes/exponents is language-heuristic and may miss novel literal forms.
- Explicitly skips “other” bases and floating-like literals.
- C++ suffix handling uses hardcoded suffix character sets and may need updates with language evolution.

Study notes:
- This pass operates on raw tokens, not `FormatToken`s.
- Good example of a style-driven textual fixer that intentionally avoids semantic parsing.

## `sources/llvm-project/clang/lib/Format/IntegerLiteralSeparatorFixer.h`
Purpose: declares the integer-literal separator fixer.

Important symbols/configuration:
- `IntegerLiteralSeparatorFixer::process(...)` is the only public API.
- Private helpers `checkSeparator` and `format`.
- Mutable `Separator` member stores active separator character selected by language/style.

Dependencies:
- `TokenAnalyzer.h`.

Integration role:
- Lightweight fixer object used by higher-level formatting pipeline when this style feature is enabled.

Risks:
- Stateful `Separator` means `process()` determines helper behavior; helper use outside that flow would be invalid.

Study notes:
- Header is intentionally minimal; most policy lives in the `.cpp`.

## `sources/llvm-project/clang/lib/Format/MacroCallReconstructor.cpp`
Purpose: rebuilds spelled macro-call structure from formatted expanded `UnwrappedLine`s so original macro calls can inherit expansion-derived formatting semantics.

Important symbols/configuration:
- `forEachToken(...)`: walks line tree recursively with parent/first-token context.
- `MacroCallReconstructor::addLine()`: feeds expanded lines into reconstruction.
- `add()`, `prepareParent()`, `getParentInResult()`, `reconstruct()`, `startReconstruction()`, `reconstructActiveCallUntil()`, `endReconstruction()`, `processNextReconstructed()`: core reconstruction state machine.
- `finalize()` and `createUnwrappedLine()` convert internal reconstructed tree back to formatter `UnwrappedLine`.
- Internal types: `LineNode`, `ReconstructedLine`, `Expansion`, `MacroCallState`.

Dependencies:
- `Macros.h`, `UnwrappedLineParser.h`, `FormatToken` macro metadata.
- LLVM debug utilities and dense sets.

Integration role:
- Second half of macro formatting support after expansion: expansion is parsed/formatted first, then reconstruction maps that structure back onto original macro-call tokens.
- Preserves child-line relationships for arguments and nested macro calls.

Risks:
- Very stateful algorithm with parallel stacks/maps (`ActiveExpansions`, `ActiveReconstructedLines`, `MacroCallStructure`, `SpelledParentToReconstructedParent`).
- Relies on precise `MacroCtx` expansion-stack invariants.
- Comments note graceful degradation for malformed macros / extra arguments; formatting may be suboptimal rather than rejected.

Study notes:
- Read together with `Macros.h` comments and `MacroExpander.cpp`.
- Key idea: tokens in reconstructed lines alias expanded-stream tokens to reuse annotation results.

## `sources/llvm-project/clang/lib/Format/MacroExpander.cpp`
Purpose: parses configured macro definitions and expands matching macro calls into synthetic `FormatToken` sequences annotated with macro-expansion provenance.

Important symbols/configuration:
- `MacroExpander::Definition`: parsed macro form with `Name`, `Params`, `Body`, `ArgMap`, `ObjectLike`.
- `DefinitionParser`: tiny parser over formatter tokens for style-provided macro-definition strings.
- `MacroExpander` constructor parses all configured macros into `ObjectLike` or arity-indexed `FunctionLike` maps.
- `expand(...)`: substitutes arguments once, copies macro-body tokens as hidden tokens, and sets `MacroCtx` roles plus expansion boundary counters.

Dependencies:
- `Macros.h`, `FormatTokenLexer`, `Encoding.h`.
- clang `SourceManager`, `Lexer`, `IdentifierTable`.
- style-provided macro definition strings.

Integration role:
- Provides formatter-local macro semantics without invoking the C preprocessor.
- Supplies inserted expanded token streams for parsing/annotation while retaining linkage to original call tokens.

Risks:
- Deliberately limited model: no recursion, stringification, token concatenation, variadics, or repeated argument expansion.
- Invalid macro definitions are silently discarded.
- “Expand each argument at most once” can diverge from real macro semantics but avoids conflicting formatting inferences.

Study notes:
- This is a formatter approximation layer, not a general preprocessor.
- The macro-context tagging (`MR_ExpandedArg`, `MR_Hidden`) is the important output for later reconstruction.

## `sources/llvm-project/clang/lib/Format/Macros.h`
Purpose: declares macro-formatting support primitives and documents their intended model and limitations.

Important symbols/configuration:
- `MacroExpander`: API for configured macro definition lookup and expansion.
- `MacroCallReconstructor`: API for mapping expanded formatted lines back to spelled macro calls.
- Extensive file comments define the isolation constraint and one-level expansion model.

Dependencies:
- `FormatToken.h`, LLVM dense maps, forward declarations for unwrapped-line types.

Integration role:
- Contract between parser/formatter stages implementing macro-aware formatting without full preprocessing.
- File comments explain the full dataflow better than the implementation files alone.

Risks:
- The documented simplifications are semantic mismatches by design; users must provide suitable macro configs.
- Reconstruction assumes expanded and spelled streams can be resynchronized at unwrapped-line boundaries.

Study notes:
- Start here before reading either macro implementation file.
- The comments are unusually important for understanding why the subsystem exists and what it will not do.

## `sources/llvm-project/clang/lib/Format/MatchFilePath.cpp`
Purpose: implements formatter-local file-path glob matching similar to POSIX `fnmatch`.

Important symbols/configuration:
- `matchFilePath(StringRef Pattern, StringRef FilePath)`.
- Supports:
  - literal chars and escaping with `\`
  - `?`
  - `*`
  - special `**` globstar behavior across path separators
  - bracket classes/ranges with optional `!` negation
- Uses recursion when expanding `*`/`**`.

Dependencies:
- LLVM `StringRef`.

Integration role:
- Utility for style/path filtering logic elsewhere in format subsystem.

Risks:
- Recursive `*` handling can have pathological behavior on adversarial patterns.
- Behavior is intentionally only “similar to” POSIX and codifies a specific `/` separator assumption.
- Escaping and bracket parsing are hand-rolled and may differ from user expectations in corner cases.

Study notes:
- Fast early reject: compares last pattern char to last filepath char when possible.
- `**` only acts as globstar in separator-aligned positions.

## `sources/llvm-project/clang/lib/Format/MatchFilePath.h`
Purpose: declares file-path pattern matching utility.

Important symbols/configuration:
- Single function `matchFilePath(llvm::StringRef Pattern, llvm::StringRef FilePath)`.

Dependencies:
- LLVM `StringRef`.

Integration role:
- Small shared helper for path-based formatting decisions.

Risks:
- None beyond the `.cpp` semantics; interface is intentionally tiny.

Study notes:
- Header carries no additional policy.

## `sources/llvm-project/clang/lib/Format/NamespaceEndCommentsFixer.cpp`
Purpose: token-analyzer pass that inserts, updates, or removes namespace end comments like `// namespace foo`.

Important symbols/configuration:
- Helpers:
  - `processTokens()` for balanced token skipping.
  - `skipAttribute()` to ignore attributes around namespace names.
  - `computeName()` extracts namespace or namespace-macro names.
  - `computeEndCommentText()` synthesizes comment text.
  - `hasEndComment()`, `validEndComment()`, `addEndComment()`, `updateEndComment()`.
- Public helpers:
  - `getNamespaceToken(...)`
  - `getNamespaceTokenText(...)`
- `NamespaceEndCommentsFixer::analyze(...)`:
  - computes affected lines,
  - rejects unbalanced braces globally,
  - supports `CompactNamespaces`,
  - respects `ShortNamespaceLines`,
  - finalizes closing brace tokens to avoid later edits.

Dependencies:
- `TokenAnalyzer`, `FormatToken`, `AnnotatedLine`, `TokenAnnotator`.
- `llvm::Regex` for validating existing comments.

Integration role:
- Post-annotation fixer pass over `AnnotatedLine`s.
- Uses matching-opening-line indices to relate `}` back to namespace starts.

Risks:
- Namespace-name extraction is heuristic, especially with namespace macros, attributes, and unusual token sequences.
- Global brace-balance bailout avoids bad edits but also suppresses fixes during incomplete edits.
- Regex-based validation can reject stylistically valid but noncanonical comments.

Study notes:
- `computeName()` is the most nuanced logic here.
- Compact namespace merging is handled by accumulating nested names until the last closing brace.

## `sources/llvm-project/clang/lib/Format/NamespaceEndCommentsFixer.h`
Purpose: declares namespace end-comment fixer and helper to identify namespace-closing braces.

Important symbols/configuration:
- `getNamespaceToken(...)`
- `NamespaceEndCommentsFixer : public TokenAnalyzer` with `analyze(...)`.

Dependencies:
- `TokenAnalyzer.h`.

Integration role:
- Entry point for the namespace comment normalization pass.

Risks:
- Helper relies on annotated-line metadata such as `MatchingOpeningBlockLineIndex`.

Study notes:
- The helper is reused in `.cpp` for compact namespace logic.

## `sources/llvm-project/clang/lib/Format/NumericLiteralCaseFixer.cpp`
Purpose: standardizes case of numeric literal components (prefix, hex digits, exponent letter, suffix) per style.

Important symbols/configuration:
- `isNumericLiteralCaseFixerNeeded()` gates by supported languages and non-`Leave` style options.
- `transformComponent()` applies upper/lower/leave policy.
- `matchesReservedSuffix()` preserves C++ standard-library-reserved suffixes and UDL-like leading `_` suffixes.
- `format()` uses `NumericLiteralInfo` to split literal into components and selectively transform each.
- `process()` lexes raw tokens, honors affected ranges and format-off/on comments, and emits replacements.

Dependencies:
- `NumericLiteralInfo`.
- clang raw lexer and style settings.
- LLVM string helpers.

Integration role:
- Another raw-token textual fixer, independent of `FormatToken` semantic annotation.

Risks:
- Depends on `NumericLiteralInfo` segmentation accuracy.
- Reserved suffix list is hardcoded to current standard set; future suffixes require maintenance.
- Leaves UDL-like suffixes unchanged by design, so style normalization is partial.

Study notes:
- Unlike separator fixer, this pass transforms subcomponents rather than regrouping digits.
- Separator char passed to `NumericLiteralInfo` differs by language (`'` vs `_`).

## `sources/llvm-project/clang/lib/Format/NumericLiteralCaseFixer.h`
Purpose: declares numeric literal case fixer.

Important symbols/configuration:
- Single public `process(const Environment&, const FormatStyle&)`.

Dependencies:
- `TokenAnalyzer.h`.

Integration role:
- Small policy object used in formatting pipeline when numeric literal case options are enabled.

Risks:
- All behavior is delegated to implementation.

Study notes:
- Minimal header; no extra semantics beyond the `.cpp`.

## `sources/llvm-project/clang/lib/Format/NumericLiteralInfo.cpp`
Purpose: computes structural positions inside a numeric literal string for reuse by fixers.

Important symbols/configuration:
- `NumericLiteralInfo::NumericLiteralInfo(StringRef Text, char Separator)` populates:
  - `BaseLetterPos`
  - `DotPos`
  - `ExponentLetterPos`
  - `SuffixPos`
- Handles binary/hex/JS octal prefixes, decimal/hex points, exponent letters (`e`/`p`), separators, and trims C++ UDL suffix scanning at `_`.

Dependencies:
- LLVM `StringExtras` / `StringRef`.

Integration role:
- Shared parser-lite utility for numeric literal transformations, especially `NumericLiteralCaseFixer`.

Risks:
- It is syntax-shape analysis only, not full language validation.
- Assumes enough regularity in token text; malformed literals may produce imperfect splits.

Study notes:
- Small but central helper; read before the numeric fixer implementations.
- `Separator` parameter is the key cross-language customization point.

## `sources/llvm-project/clang/lib/Format/NumericLiteralInfo.h`
Purpose: declares the numeric-literal structure helper.

Important symbols/configuration:
- `NumericLiteralInfo` stores component positions, defaulting to `StringRef::npos`.
- Constructor accepts literal text and optional separator char.

Dependencies:
- LLVM `StringRef`.

Integration role:
- Shared data structure for numeric literal fixer passes.

Risks:
- Public mutable fields mean callers rely on constructor invariants rather than encapsulation.

Study notes:
- Header is straightforward; semantics come from the constructor implementation.

## `sources/llvm-project/clang/lib/Format/ObjCPropertyAttributeOrderFixer.cpp`
Purpose: token-analyzer pass that canonicalizes attribute ordering inside Objective-C `@property(...)` declarations.

Important symbols/configuration:
- Constructor builds `SortOrderMap` from `Style.ObjCPropertyAttributeOrder`.
- `ObjCPropertyEntry` stores `Attribute` plus optional `Value` for forms like `getter=foo`.
- `sortPropertyAttributes(...)`:
  - scans tokens between parens,
  - accepts identifiers and `class`,
  - removes duplicates,
  - preserves unknown attributes by assigning them trailing order via `try_emplace`,
  - emits replacement over full attribute span.
- `analyzeObjCPropertyDecl(...)` locates `@property` and matching parens.
- `analyze(...)` visits affected `LT_ObjCProperty` lines and acts on the first `TT_ObjCProperty` token.

Dependencies:
- `TokenAnalyzer`, `FormatToken`, `FormatTokenLexer` keyword table, `AnnotatedLine`.
- Style option `ObjCPropertyAttributeOrder`.

Integration role:
- Style-driven cleanup pass after lines/tokens are identified as Objective-C property declarations.

Risks:
- Bails out on unexpected token shapes instead of partially fixing.
- Duplicate removal is unconditional once encountered.
- Ordering of unknown attributes depends on encounter order after known style entries.

Study notes:
- This pass is intentionally conservative and textual.
- Matching uses token classification done earlier (`TT_ObjCProperty`, `LT_ObjCProperty`), so it depends on upstream annotation quality.

## `sources/llvm-project/clang/lib/Format/ObjCPropertyAttributeOrderFixer.h`
Purpose: declares the ObjC property attribute ordering fixer.

Important symbols/configuration:
- `ObjCPropertyAttributeOrderFixer : public TokenAnalyzer`.
- Private helpers `analyzeObjCPropertyDecl` and `sortPropertyAttributes`.
- `SortOrderMap` stores style-derived priority.

Dependencies:
- `TokenAnalyzer.h`.

Integration role:
- Pass object for Objective-C property normalization in the formatting pipeline.

Risks:
- Private ordering map is initialized only from style; empty/partial style configs directly shape pass behavior.

Study notes:
- Header reflects a narrow, single-purpose fixer layered atop earlier token/line analysis.
