# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/partialGrammar.ml

## Purpose
`partialGrammar.ml` joins multiple partial grammar units into one parameterized grammar. It merges declarations, renames colliding private nonterminals, merges public split definitions, and performs extensive well-formedness checks.

## Important APIs/data structures
The exported entry point is `join_partial_grammars`. Internally, important structures include mutable name registries, `renaming`, `symbol_kind` (`PublicNonTerminal`, `PrivateNonTerminal`, `Token`, `DontKnow`), `symbol_table`, and the `empty_grammar` accumulator. Key functions are `join_declaration`, `join_postlude`, `rewrite_*`, `alphaconvert_rule`, `symbols_of`, `merge_rules`, `check_parameterized_grammar_is_well_defined`, and the private-name renaming helpers `restrict`/`rename`.

## Control flow
The pipeline first dealiases token aliases, folds declarations and postludes into a global grammar shell, analyzes each partial grammar’s symbol usage, resolves private-symbol clashes by filename-based renaming, merges rules across units, then validates the final grammar. Validation covers start-symbol existence and typing, `%type` and `%on_error_reduce` references, symbol-attribute references, undefined symbol use, duplicate producer identifiers, `%prec` correctness, `%inline` restrictions, and unused-token warnings.

## Dependencies
It depends on `Stdcompat`, `Syntax`, `Positions`, `Parameters`, `ExpandTokenAliases`, `Settings`, `Error`, `Misc`, and core map/set/hashtable types.

## Integration points
This module is the assembly point between parsed partial grammars and the rest of the compiler pipeline. Downstream passes assume the returned grammar has globally unique private names, merged public definitions, and validated parameterized references.

## Risks
This module combines name binding, scoping, and semantic validation, so small mistakes have wide effects. Renaming private symbols emits notes to `stderr`, which is operationally visible. Validation depends on multiple phase assumptions, including proper earlier anonymous-rule handling and consistent parameter arities across split definitions.

## Test/build signals
User-facing errors and warnings produced here are primary signals: undefined symbols, arity mismatches, illegal `%inline` use, duplicate definitions, and unused tokens. Multi-file grammars with split public rules and clashing private names are especially important regression cases.
