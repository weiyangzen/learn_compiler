# Research: sources/coccinelle/parsing_cocci/adjacency.mli

## Purpose
This interface exposes the adjacency pass for parsed semantic patches. It intentionally keeps the public API down to one transformation function.

## Important APIs/Data Structures
- `compute_adjacency : Ast0_cocci.rule -> Ast0_cocci.rule`: transforms an AST0 rule by annotating or updating adjacency metadata.

## Control Flow
- Callers provide an `Ast0_cocci.rule` after parsing and receive a rewritten rule back.
- The single-function surface implies that traversal details, mutable state, and adjacency heuristics are implementation concerns hidden in `adjacency.ml`.

## Dependencies
- `Ast0_cocci.rule`: the pass operates directly on the parsed semantic-patch representation.

## Integration Points
- This interface is the handoff point between parsing and later normalization/matching passes that need adjacency data.
- Because the signature is narrow, callers are discouraged from depending on internal helper behavior.

## Risks
- The interface does not describe preconditions, so callers must know from pipeline context when adjacency should be computed.
- Any future need for configuration or partial traversal would require broadening the public contract.

## Test/Build Signals
- The build signal is simple: `adjacency.ml` must implement this exact function.
- There are no tests or additional exported probes here, so regressions surface through downstream behavior and compilation.

