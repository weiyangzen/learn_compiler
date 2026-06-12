# Research: sources/coccinelle/parsing_cocci/context_neg.mli

## Purpose
This interface exposes the context-detection pass that pairs minus and plus `Ast0` trees and reclassifies shared structure as context. It also makes the internal minus/plus candidate tables observable to other parsing code.

## Important APIs/Data Structures
- `context_neg` is the only behavioral entry point and returns aligned minus/plus top-level pairs.
- `minus_table` and `plus_table` are exported mutable hash tables keyed by integer index paths, storing candidate `Ast0.anything` nodes together with child-context signatures.

## Control Flow
- The interface implies a two-input reconciliation step rather than a simple unary AST transform.
- Exporting the tables shows that the implementation is intentionally stateful and may support debugging or post-pass inspection in addition to returning paired trees.

## Dependencies
- Interface-level dependencies are `Ast0_cocci` and `Common`.
- The implementation hides the details of visitors, equality checking, and line-based realignment.

## Integration Points
- Callers preparing minus/plus trees for insertion or prototype synthesis can run `context_neg` to obtain context-aware pairings.
- Any code reading `minus_table` or `plus_table` must respect that their contents are only meaningful immediately after a `context_neg` run.

## Risks
- Exported mutable tables create hidden global state coupling between callers.
- The interface does not document lifecycle rules for clearing or reusing these tables, so misuse can produce stale-debugging or accidental dependency issues.

## Test/Build Signals
- Interface changes will break consumers at compile time.
- Behavioral regressions need integration tests because the signature alone does not reveal the structural matching policy or its failure modes.
