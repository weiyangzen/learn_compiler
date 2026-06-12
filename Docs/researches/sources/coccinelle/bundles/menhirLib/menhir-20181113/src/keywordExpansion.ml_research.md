# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/keywordExpansion.ml

## Purpose
`keywordExpansion.ml` rewrites semantic actions to eliminate high-level position and offset keywords early in the pipeline. Its goal is to preserve semantics while simplifying later transformations such as `%inline`.

## Important APIs/data structures
`expand_grammar` is the exported entry point. Internally, `symbolstartpos` builds IL expressions plus a `KeywordSet` dependency set, `define` and `define_as_tuple` inject generated bindings via `Action.define`, and `expand_loc`, `expand_ofs`, `expand_symbolstartpos`, and `expand_startend` implement the rewrite rounds. The module uses IL constructors (`EVar`, `EIfThenElse`, `ETuple`, `ERecordAccess`) and `GrammarFunctor.Make` to compute nullability/epsilon analysis.

## Control flow
The pipeline is staged deliberately: first expand location keywords, then offsets to positions, then `$symbolstartpos`, then remaining `$startpos`/`$endpos` forms. `analysis` silently builds a grammar analysis environment so `symbolstartpos` can optimize away runtime comparisons for definitely nullable or definitely non-nullable symbols. `expand_branch`, `expand_rule`, and `expand_grammar` map the action rewrite over the whole grammar.

## Dependencies
Key dependencies are `UnparameterizedSyntax`, `Keyword`, `IL`, `CodeBits`, `Action`, `GrammarFunctor`, and grammar nullability/FIRST analysis.

## Integration points
Inlining relies on this pass having already removed raw `$startpos`, `$endpos`, and `$symbolstartpos` forms. Generated bindings also become part of later OCaml code generation and conflict analysis for `$endpos($0)` use.

## Risks
The module depends on subtle positional semantics, especially for epsilon productions and physical vs structural equality in generated position comparisons. Reordering the expansion rounds would change behavior. Several impossible cases are guarded only by `assert false`.

## Test/build signals
Comments explicitly tie this pass to later `%inline` correctness. Good signals are successful inlining, preserved location semantics in generated parsers, and absence of malformed action-variable references in downstream code.
