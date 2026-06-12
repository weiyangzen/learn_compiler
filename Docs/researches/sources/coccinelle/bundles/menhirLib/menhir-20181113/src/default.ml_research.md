# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/default.ml

## Purpose
Computes default reductions for LR(1) states and exposes helper predicates for reduction/error behavior after that optimization is applied.

## Important APIs/Data Structures
- `has_default_reduction : Lr1.node -> (Production.index * TerminalSet.t) option` is tabulated over all states.
- `has_reduction : Lr1.node -> Terminal.t -> Production.index option` merges explicit and default reductions.
- `causes_an_error : Lr1.node -> Terminal.t -> bool` detects failure on a real token.
- Internal `reductions_on` reads raw reduction tables without defaults.

## Control Flow
At initialization, the module scans every LR(1) state with `Misc.tabulateo`. It rejects states marked `Lr1.forbid_default_reduction`; otherwise it allows a default reduction when the inverted reduction map is a singleton and transitions are purely nonterminal. Logging reports how many states qualify. Runtime queries then read the cached table and apply straightforward token-specific checks.

## Dependencies
Uses `Grammar`, `Conflict` for ordering side effects, `Lr1`, `ProductionMap`, `SymbolMap`, `TerminalMap`, `TerminalSet`, `Error.logC`, and `Time.tick`.

## Integration Points
The code back-end, Coq back-end, and error analysis rely on these decisions to know when the parser reduces without consulting lookahead. It encapsulates policy choices around `%nonassoc`, end-of-stream reductions, and shiftless states.

## Risks
Default reductions deliberately trade code size and error behavior. The policy is sensitive to conflict resolution and may affect error diagnostics. The implementation assumes at most one reduction per lookahead after conflict handling and uses assertions to enforce that invariant.

## Test/Build Signals
Initialization emits a count of default-reduction states and a timing tick. Regressions usually surface through changed automaton behavior, parser code generation, or syntax-error explanation differences.
