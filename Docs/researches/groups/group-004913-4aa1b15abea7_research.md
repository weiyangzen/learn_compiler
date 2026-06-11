## `sources/llvm-project/clang/lib/Format/TokenAnnotator.h`

Defines the post-parse annotation layer between `UnwrappedLine` parsing and final line breaking. `AnnotatedLine` wraps parser output, stitches token `Previous`/`Next` chains, owns nested child lines, and records formatting-facing metadata such as `Type`, scope depth, preprocessor state, `Affected`, `ContainsMacroCall`, and `ReturnTypeWrapped`.

Important symbols:
- `LineType` classifies logical lines for later spacing/breaking rules (`LT_AccessModifier`, `LT_ObjCMethodDecl`, `LT_RequiresExpression`, etc.).
- `ScopeType` tracks semantic nesting categories used by annotation logic.
- `AnnotatedLine::mightBeFunctionDefinition()`, `startsWithNamespace()`, `startsWithExportBlock()` are cheap structural predicates reused later.
- `TokenAnnotator` exposes the main pipeline entrypoints: `annotate()` and `calculateFormattingInformation()`. Private helpers indicate its responsibilities: split penalties, spacing decisions, forced/allowed breaks, return-type handling, and column-list analysis for initializers.

Dependencies are tight with `UnwrappedLineParser.h` and transitively `FormatToken`, `FormatStyle`, `AdditionalKeywords`, and `LangOptions`. This header is the contract that `UnwrappedLineFormatter` consumes after parser/token classification is done.

Integration role: parser builds `UnwrappedLine`; annotator upgrades it into token streams with semantic-ish formatting hints; formatter then uses those hints for line joining and optimal breaking. The destructor’s cleanup of token roles/children suggests `FormatToken` state is reused across passes and must be normalized carefully.

Risks/study notes:
- `AnnotatedLine` owns child lines manually via raw pointers; lifetime/reset behavior matters.
- Constructor rewires token links unconditionally, so stale token graph state from prior passes is intentionally overwritten.
- The FIXME in `addChildren()` notes child insertion leaves `Previous` relationships imperfect across nested children, implying downstream code relies on that historical quirk.
- `ContainsMacroCall` and `Computed` are key flags for avoiding unsafe one-line formatting and repeated recomputation.

## `sources/llvm-project/clang/lib/Format/UnwrappedLineFormatter.cpp`

Implements the main formatting engine that takes `AnnotatedLine`s plus annotation metadata and produces whitespace/layout decisions. It combines indentation tracking, optional line merging, and per-line formatting strategies ranging from “keep existing breaks” to a Dijkstra-style optimal line-break search.

Important symbols and subsystems:
- `LevelIndentTracker` computes indentation per nesting level, including special handling for PP directives, access modifiers, goto labels, and continuation lines.
- `LineJoiner` opportunistically merges adjacent unwrapped lines based on `FormatStyle` knobs (`AllowShortFunctionsOnASingleLine`, compact namespaces, short blocks/case labels/PP directives, etc.).
- `markFinalized()` is macro-aware: expanded macro arguments are deliberately reset for a later unexpanded formatting pass instead of being finalized immediately.
- `LineFormatter` is the common base for three strategies:
  - `NoColumnLimitLineFormatter`
  - `NoLineBreakFormatter`
  - `OptimizingLineFormatter`
- `OptimizingLineFormatter::analyzeSolutionSpace()` is the core search: it explores `LineState` nodes with penalties, bounded by large state-count cutoffs.

Dependencies include `UnwrappedLineFormatter.h`, `FormatToken.h`, `NamespaceEndCommentsFixer.h`, `WhitespaceManager.h`, LLVM debug support, and many token/line properties set earlier by parsing/annotation. It relies heavily on `ContinuationIndenter` APIs (`mustBreak`, `canBreak`, `addTokenToState`, `getInitialState`).

Integration role:
- This is the bridge from annotated structure to actual whitespace edits.
- `UnwrappedLineFormatter::format()` decides line-by-line whether to leave lines untouched, adjust indentation only, join lines, or run one of the line formatters.
- `formatFirstToken()` and `computeNewlines()` centralize leading newline/indent policy, including namespace empty-line policy, access-specifier spacing, PP indentation, and EOF behavior.

Risks/study notes:
- Behavior is style-driven and highly branchy; regressions tend to come from interactions between short-line merging and brace-wrapping flags.
- Macro expansion handling is subtle: formatting happens once on expanded tokens and again on reconstructed unexpanded arguments.
- Search complexity is explicitly guarded (`25,000,000` / `50,000` thresholds), so pathological lines may fall back imperfectly rather than exhaustively.
- `LineJoiner` mutates `Level` when compacting namespaces, so later indentation logic depends on those in-place adjustments.

## `sources/llvm-project/clang/lib/Format/UnwrappedLineFormatter.h`

Small interface header for the formatter stage. It declares `UnwrappedLineFormatter`, which formats a vector of `AnnotatedLine*` and returns an accumulated penalty, with optional dry-run mode, indentation offsets, and start-column controls.

Important symbols:
- `format(...)` is the public entrypoint; the parameter set shows this class serves both real formatting and speculative formatting of nested blocks.
- `formatFirstToken(...)` handles line-leading whitespace/newline insertion.
- `getColumnLimit(...)` adjusts effective width for continued PP directives.
- `PenaltyCache` memoizes dry-run penalty results by `(AnnotatedLine vector pointer, additional indent)`.

Dependencies are minimal but important: `ContinuationIndenter.h`, plus forward-declared `WhitespaceManager`. Constructor wiring shows the formatter needs `FormatStyle`, `AdditionalKeywords`, `SourceManager`, and mutable `FormattingAttemptStatus`.

Integration role: this is the orchestrator object used by higher-level formatting code and recursively by nested block formatting. The cache suggests nested dry-run evaluations are common and performance-sensitive.

Risks/study notes:
- Cache key uses container address plus indent, so correctness assumes stable `Lines` storage during formatting.
- The class is stateful via `PenaltyCache` and the injected collaborators; not just a pure algorithm wrapper.
- `FormattingAttemptStatus` is only passed in, so callers likely use it to detect incomplete formatting when parser/annotator mark lines invalid.

## `sources/llvm-project/clang/lib/Format/UnwrappedLineParser.cpp`

This is the largest structural parser in the subset: it turns a token stream into `UnwrappedLine`s, classifies many brace/token roles early, manages nested child blocks, handles language-specific constructs, and performs macro-expansion-aware reconstruction.

Purpose and architecture:
- `parse()` drives full-file parsing, supports repeated passes across PP branch combinations, emits expanded lines first when macro expansion produced alternate structure, then emits normal lines.
- `parseFile()`, `parseLevel()`, and `parseStructuralElement()` are the main recursive descent backbone.
- `addUnwrappedLine()` is the key sink: it stores completed lines, manages Whitesmiths adjustments, flushes PP directives, and reconstructs unexpanded macro-call lines from expanded structure.

Important symbols/features:
- RAII helpers: `ScopedDeclarationState`, `ScopedLineState`, `CompoundStatementIndenter`, `ScopedTokenPosition`.
- Brace and block classification: `calculateBraceTypes()`, `parseBlock()`, `tryToParseBracedList()`, `parseChildBlock()`, `parseParens()`, `parseSquare()`.
- Language-specific parsing branches cover C/C++, Objective-C, Java, JavaScript/TypeScript, C#, Verilog, Proto, TableGen.
- Control-flow handling: `parseIfThenElse()`, `parseForOrWhileLoop()`, `parseDoWhile()`, `parseSwitch()`, `parseTryCatch()`, `parseCaseLabel()`, `parseLabel()`.
- C++20 constraints support is explicit: `parseRequires()`, `parseRequiresClause()`, `parseRequiresExpression()`, `parseConstraintExpression()`.
- Macro-aware token stream rewriting lives in `readToken()` and `parseMacroCall()`, using `Macros.expand(...)`, `Unexpanded`, `ExpandedLines`, and reconstruction state.

Dependencies visible here include `FormatToken`, `FormatTokenSource`, `Macros`, `TokenAnnotator`, Clang token kinds, LLVM ADT/support utilities, and regex/comment policy via `Style.CommentPragmas`. This file is deeply coupled to `FormatStyle` options.

Integration role:
- Produces `UnwrappedLine`s consumed by `AnnotatedLine`/`TokenAnnotator`.
- Encodes many formatting-relevant token types early (`TT_ControlStatementLBrace`, `TT_NamespaceLBrace`, `TT_FunctionLBrace`, `TT_CaseLabelColon`, etc.), so later stages depend on parser classification being correct.
- Preprocessor/include-guard logic alters indentation and even reruns parsing across conditional-compilation branch combinations.

Risks/study notes:
- It mixes structural parsing, style heuristics, token reclassification, macro expansion, and language dialect handling in one unit; local changes can have wide cross-language impact.
- Many decisions are heuristic rather than grammar-complete (`requires` disambiguation, braced-list vs block detection, JS ASI, macro call identification).
- Optional-brace/removal/insertion logic mutates token relationships (`MatchingParen`, `Optional`, `BraceCount`) and depends on later passes respecting those marks.
- PP handling is nontrivial: include guard detection, branch enumeration, PP indentation levels, unreachable branch skipping, and macro-body parsing all interact.
- Good study path: `parse()` -> `parseFile()` -> `parseLevel()` -> `parseStructuralElement()` -> `parseBlock()/addUnwrappedLine()`, then separately trace macro expansion and `requires` parsing.
