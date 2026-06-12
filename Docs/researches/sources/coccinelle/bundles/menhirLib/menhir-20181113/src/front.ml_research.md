# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/front.ml

## Purpose
Runs Menhir’s front-end pipeline from grammar-file loading through expansion, trimming, optional type inference, keyword expansion, optional `%inline` expansion, and preprocess-only exit modes.

## Important APIs/Data Structures
- `load_partial_grammar : string -> Syntax.partial_grammar`.
- Global values rebound through the pipeline: `grammars`, `grammar`, `sorts`, and final `grammar, ocaml_types_have_been_checked`.
- Final exports are `grammar : UnparameterizedSyntax.grammar` and `ocaml_types_have_been_checked`.

## Control Flow
The module is almost entirely top-level side effects. It validates filename suffixes, reads all input grammars, parses them with `Driver.grammar`, transforms anonymous rules, joins partial grammars, infers parameter sorts, selectively and then fully expands parameterized nonterminals, drops parameterization, optionally writes token types or inference/dependency artifacts and exits, trims unreachable symbols, performs optional OCaml type inference, expands position keywords, optionally inlines `%inline` rules, and finally handles preprocess-only modes.

## Dependencies
Direct dependencies include `Settings`, `Error`, `InputFile`, `IO`, `Driver`, `Lexer`, `Anonymous`, `PartialGrammar`, `SortInference`, `SelectiveExpansion`, `CheckSafeParameterizedGrammar`, `Drop`, `TokenType`, `Reachability`, `Infer`, `KeywordExpansion`, `NonTerminalDefinitionInlining`, `UnparameterizedPrinter`, and `Time`.

## Integration Points
This is the central producer of the normalized grammar consumed by `GrammarFunctor`, back-ends, and inference-sensitive modules. It also owns the control-flow branches for CLI modes such as `--only-tokens`, `--infer`, and `--only-preprocess`.

## Risks
Because the module performs work at initialization time, import order matters and alternative reuse is hard. Many modes terminate the process directly. The pipeline assumes earlier well-formedness checks already happened in parser/AST construction stages.

## Test/Build Signals
The module emits multiple `Time.tick` markers for pipeline stages and fails fast on invalid filenames or parsing errors. End-to-end parser generation exercises this module most directly.
