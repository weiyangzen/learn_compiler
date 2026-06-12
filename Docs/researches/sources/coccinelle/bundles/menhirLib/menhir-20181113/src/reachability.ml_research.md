# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/reachability.ml

## Purpose
This module trims an unparameterized grammar to the nonterminals reachable from declared start symbols and warns about unreachable rules.

## Important APIs/Data Structures
- `trim : UnparameterizedSyntax.grammar -> UnparameterizedSyntax.grammar` is the only exported operation.
- Internal helpers `visit`, `visitb`, and `visits` perform DFS over rules and branch producers.
- Reachable symbols are tracked with `StringSet`; rules/types/on-error maps are filtered with `StringMap.restrict`.

## Control Flow
- `trim` first rejects grammars with no start symbols by calling `Error.error`.
- It then folds `visit` over all start symbols, recursively walking referenced nonterminals and treating missing rule entries as terminals.
- After reachability is computed, `StringMap.iter` emits grammar warnings for unreachable rules.
- Finally, it returns a copied grammar where `rules`, `types`, and `on_error_reduce` are domain-restricted to the reachable set.

## Dependencies
- Opens `UnparameterizedSyntax`.
- Uses `StringMap`, `StringSet`, and `Error`.
- Depends on `producer_symbol` from grammar syntax utilities.

## Integration Points
- This pass belongs early in grammar normalization, before downstream analyses waste effort on dead rules.
- It preserves token declarations while pruning nonterminal-centric maps.
- Warning emission makes it both an optimization pass and a user-facing diagnostics stage.

## Risks
- Any missing rule entry is treated as a terminal and merely asserted to be known; malformed grammars could therefore fail with assertions instead of richer diagnostics.
- Only certain grammar fields are restricted; other metadata must remain consistent with the pruned grammar elsewhere.

## Test/Build Signals
- The implementation is intentionally small and single-purpose.
- Presence of both a hard error for zero start symbols and warnings for unreachable rules shows this pass participates directly in grammar validation.
