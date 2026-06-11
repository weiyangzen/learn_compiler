## `sources/llvm-project/clang/lib/Format/Format.cpp`
Purpose: central implementation file for `clang::format` style parsing, preset style construction, config discovery/loading, include/import sorting, cleanup helpers, and the end-to-end reformat pipeline.

- Important symbols/configuration:
  - YAML bindings dominate the top half: `ScalarEnumerationTraits`, `MappingTraits`, and `DocumentListTraits<std::vector<FormatStyle>>` map `.clang-format` keys to `FormatStyle` fields, including many backward-compatibility aliases (`"true"/"false"`, deprecated keys, legacy enum spellings).
  - Preset expansion helpers `expandPresetsBraceWrapping`, `expandPresetsSpaceBeforeParens`, and `expandPresetsSpacesInParens` translate compact preset knobs into detailed per-flag state.
  - Predefined style builders `getLLVMStyle`, `getGoogleStyle`, `getChromiumStyle`, `getMozillaStyle`, `getWebKitStyle`, `getGNUStyle`, `getMicrosoftStyle`, `getClangFormatStyle`, `getNoStyle` establish large default matrices for language/style combinations.
  - `parseConfiguration` parses YAML into one or more `FormatStyle` objects, selects the active language style, builds `StyleSet`, enforces conflicts such as `InsertTrailingCommas` vs bin packing, and validates `QualifierOrder`.
  - `getStyle` resolves `-style=` input from inline YAML, explicit config file, or parent-directory `.clang-format` / `_clang-format`, including inheritance via `InheritConfig`.
  - Reformatting is implemented in `internal::reformat`, which builds a pass pipeline over `Environment`: literal fixers, qualifier alignment, paren/brace/semicolon editing, enum comma editing, namespace comment fixing, using-sorter, definition-block separation, Objective-C attribute ordering, JS requoting, main formatting, and optional trailing-comma insertion.
  - Utility analyzers/classes include `Formatter`, `Cleaner`, `ParensRemover`, `BracesInserter`, `BracesRemover`, `SemiRemover`, `EnumTrailingCommaEditor`, `JavaScriptRequoter`, `TrailingCommaInserter`, `ObjCHeaderStyleGuesser`.

- Dependencies/integration role:
  - Pulls together many format subsystems: `UnwrappedLineFormatter`, `DefinitionBlockSeparator`, numeric/integer literal fixers, `NamespaceEndCommentsFixer`, `QualifierAlignmentFixer`, `UsingDeclarationsSorter`, JS import sorting, and tooling include management via `clang::tooling::HeaderIncludes`.
  - Bridges public API in `Format.h` to internal lexer/token/analyzer infrastructure and `tooling::Replacements`.
  - Language-sensitive logic spans C/C++/ObjC/Java/JavaScript/Proto/TextProto/TableGen/C#/JSON/Verilog and config selection by filename/comment sniffing.

- Risks:
  - Backward-compatibility translation is complex and stateful; multiple deprecated keys can rewrite modern fields after parsing, so behavior changes can be subtle.
  - Several routines rely on heuristics rather than full semantics: language guessing for `.h`, Objective-C header detection, MPEG-TS/XML avoidance, include-block detection, raw string suppression during include sorting.
  - Multi-pass formatting repeatedly applies replacements and rebuilds `Environment`; ordering matters and can create no-op/conflicting edits, especially around qualifier alignment and cleanup.
  - Some error handling is intentionally weak in release paths: certain replacement-add failures are printed/asserted rather than robustly recovered.
  - `sortCppIncludes` and `sortJavaImports` rewrite whole blocks; cursor preservation and CRLF normalization are handled, but block/comment/raw-string edge cases are sensitive.

- Study notes:
  - Read this file in layers: YAML/config parsing first, style preset construction second, then the `internal::reformat` pass pipeline.
  - The `FormatStyle` API surface is effectively defined here as much as in headers; this file is the authoritative place for option defaults and legacy key behavior.
  - `getFormattingLangOpts`, `guessLanguage`, and `getStyle` are the main entry points for “how formatting context is chosen before token formatting begins”.

## `sources/llvm-project/clang/lib/Format/FormatInternal.h`
Purpose: declares the internal overload of `reformat` that formats embedded fragments with caller-supplied surrounding-column context.

- Important symbols/configuration:
  - `internal::reformat(const FormatStyle&, StringRef Code, ArrayRef<tooling::Range>, unsigned FirstStartColumn, unsigned NextStartColumn, unsigned LastStartColumn, StringRef FileName, FormattingAttemptStatus *Status)`.
  - The header comment explains the contract for fragment formatting inside surrounding code, especially raw-string-like embedded content:
    - `FirstStartColumn`: where fragment starts.
    - `NextStartColumn`: indentation imposed on subsequent fragment lines.
    - `LastStartColumn`: ending column to use when the last line is empty.

- Dependencies/integration role:
  - Includes only public-facing formatting/tooling types (`FormatStyle`, `tooling::Replacements`, `FormattingAttemptStatus`) and exposes an internal hook used by implementation files that need richer context than the public `reformat` wrapper.
  - Serves as the ABI boundary inside the formatting library between public simple entry points and context-aware fragment formatting.

- Risks:
  - Column-context semantics are easy to misuse; incorrect `First/Next/LastStartColumn` values will mis-indent embedded fragments even if core formatting logic is correct.
  - The interface assumes callers understand range extension and fragment-surroundings interaction; this is not a generic text-formatting API.

- Study notes:
  - Pair this header with `internal::reformat` in `Format.cpp`; the header comment is the clearest explanation of why the extra column parameters exist.
  - Useful when tracing formatting of raw strings or nested source snippets, not just whole-file formatting.

## `sources/llvm-project/clang/lib/Format/FormatToken.cpp`
Purpose: implements token-level helper behavior used by the formatter, especially token classification, style-sensitive token predicates, and column-layout logic for comma-separated lists.

- Important symbols/configuration:
  - `getTokenTypeName(TokenType)` maps internal `TokenType` enum values to printable names via `LIST_TOKEN_TYPES`.
  - `FormatToken::isQtProperty`, `isTypeName`, `isTypeOrIdentifier`, `isBlockIndentedInitRBrace`, and `opensBlockOrBlockTypeList` encode style/language-aware token classification rules.
  - Static sorted tables `QtPropertyKeywords` and `CppNonKeywordTypes` provide fast binary-search based recognition of common non-keyword identifiers.
  - `CommaSeparatedList` implements column formatting heuristics:
    - `precomputeFormattingInfos` builds candidate `ColumnFormat`s based on item widths, comments, nesting, `ColumnLimit`, `AlignAfterOpenBracket`, `Cpp11BracedListStyle`, JS array behavior, and `BinPackLongBracedList`.
    - `formatAfterToken` applies the chosen column layout during continuation indentation.
    - `getColumnFormat` selects the widest viable layout under remaining characters.
  - `startsNextParameter` decides whether a token begins a new parameter/argument-like item, with special handling for ctor initializers, proto selectors, and Qt properties.

- Dependencies/integration role:
  - Depends on `ContinuationIndenter` and token metadata from `FormatToken.h`; it is part of the low-level decision layer consumed by the main formatting pass.
  - Feeds style-sensitive behavior into line breaking and alignment without doing source rewriting itself.

- Risks:
  - Token classification is heuristic and style-dependent; incorrect token typing upstream can cascade into bad indentation or wrapping.
  - Column formatting has many guardrails (`few elements`, `separating comments`, nested braced lists, width variance threshold), so small changes can affect many layouts.
  - `isTypeName` supplements lexer keywords with a fixed identifier allowlist; this improves common cases but is inherently incomplete for user-defined/project-local types.

- Study notes:
  - This file is a good entry point for understanding how `FormatToken` metadata influences layout decisions before full line formatting.
  - The `CommaSeparatedList` logic is one of the more concrete examples of clang-format’s cost-model style: generate candidate layouts, reject unstable/ugly ones, then let the indenter consume the chosen plan.
