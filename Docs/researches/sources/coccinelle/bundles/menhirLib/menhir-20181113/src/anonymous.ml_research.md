# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/anonymous.ml

## Purpose
This pass eliminates anonymous rules by replacing each one with a fresh `%inline` nonterminal definition and a reference to that nonterminal.

## Important APIs/Data Structures
- `transform_partial_grammar : partial_grammar -> partial_grammar` is the public entry point.
- Internal free-name collectors `fn_parameter`, `fn_branch`, and `fn_branches` determine which enclosing parameters are actually needed.
- The `Run` functor encapsulates mutable state: a fresh-name counter and an accumulator `rules`.
- `anonymous` builds the synthesized parameterized rule and returns an application referencing it.

## Control Flow
`transform_partial_grammar` instantiates `Run`, rewrites each rule recursively, and prepends newly synthesized rules to the original list. During traversal, `transform_parameter` rewrites nested anonymous branches first, then `anonymous` computes the free formal parameters used by the branch body, generates a fresh `__anonymous_N` nonterminal, records a `%inline` rule for it, and replaces the original anonymous node with a parameter application to the fresh symbol.

## Dependencies
It depends on `Syntax`, `Parameters`, `Positions`, `StringSet`, and `Misc.postincrement`.

## Integration Points
Later passes such as `SortInference` and `SelectiveExpansion` assume `ParameterAnonymous` nodes are already gone; both contain assertions reflecting that phase ordering.

## Risks
This pass assumes free symbols of an anonymous rule are drawn from the enclosing rule parameters, but does not check that itself. Rule insertion order changes because synthesized rules are prepended, which could affect diagnostics or pretty-printing expectations.

## Test/Build Signals
Useful signals are: anonymous rules become named `%inline` rules, only actually free parameters are retained, nested anonymous rules are recursively eliminated, and no `ParameterAnonymous` survives in the result.
