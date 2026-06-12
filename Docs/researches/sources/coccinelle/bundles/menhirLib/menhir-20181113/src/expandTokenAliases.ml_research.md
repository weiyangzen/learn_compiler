# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/expandTokenAliases.ml

## Purpose
Eliminates token-alias references from partial grammars before grammar joining, while preserving alias declarations themselves.

## Important APIs/Data Structures
- `aliasmap = (terminal * Positions.t) StringMap.t`.
- Collection helpers: `collect_aliases_from_declaration`, `collect_aliases_from_grammar`, `collect_aliases_from_grammars`.
- Rewriters: `dealias_terminal`, `dealias_symbol`, `dealias_parameter`, `dealias_branch`, `dealias_rule`, `dealias_decl`, `dealias_grammar`.
- Public entry point `dealias_grammars`.

## Control Flow
The module is explicitly two-phase. It first scans every partial grammar declaration to build a global alias map, rejecting duplicate alias definitions with positional errors. It then walks declarations, parameters, producers, branches, and rules to replace quoted aliases with canonical token identifiers. Undeclared aliases fail immediately.

## Dependencies
Uses `Syntax`, `Positions`, `StringMap`, and `Error`.

## Integration Points
This pass sits early in the front-end pipeline, before partial grammars are joined. It allows aliases declared in one partial grammar to be used in another, so it must see the whole input set together.

## Risks
Alias detection is syntactic: a token starting with `"` is assumed to be an alias. If upstream syntax changes, this heuristic would need revision. The transformation is manual and recursive rather than visitor-based, so new syntax forms can be missed if the AST evolves.

## Test/Build Signals
Duplicate or missing aliases surface as immediate `Error.error` reports with source positions. Successful preprocessing should leave later phases unaware of aliases except for preserved declarations.
