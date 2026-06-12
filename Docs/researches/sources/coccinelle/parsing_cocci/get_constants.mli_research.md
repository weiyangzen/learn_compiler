# Research: sources/coccinelle/parsing_cocci/get_constants.mli

## Purpose
This interface exposes the constant-extraction pass used to summarize each parsed SmPL rule by a list of characteristic strings.

## Important APIs/Data Structures
- `get_constants : Ast_cocci.rule list -> string list list` returns one constant list per rule.

## Control Flow
- The interface hides substantial internal policy: rule-order processing, dependency suppression, inherited-variable checks, and plus/minus interaction all sit behind one call.
- The list-of-lists result indicates rule-local summaries, not a single global constant pool.

## Dependencies
- Interface-level dependency is `Ast_cocci.rule`.

## Integration Points
- Suitable for prefiltering/indexing stages that operate on parsed rules without needing the full matching engine.

## Risks
- The signature does not reveal that an internal `No_info` path can degrade all outputs to empty lists.
- Callers may mistake the returned strings for exhaustive lexical requirements rather than heuristic selectors.

## Test/Build Signals
- Interface changes are compile-time visible.
- Behavioral validation should compare extracted constants on known rules with and without dependencies or inherited bindings.
