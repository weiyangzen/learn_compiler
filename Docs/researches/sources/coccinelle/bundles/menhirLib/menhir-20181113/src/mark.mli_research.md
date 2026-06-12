# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/mark.mli

## Purpose
`mark.mli` exposes a tiny abstract “mark” service for identity-based visitation and tagging.

## Important APIs/data structures
The interface contains abstract `type t`, `fresh`, `same`, and distinguished `none`. The comments define the semantics precisely: marks are unique by creation event, and `none` is just an initial fresh mark.

## Control flow
The intended use is ephemeral tagging: allocate a mark for a traversal, stamp visited nodes, and compare marks via `same`.

## Dependencies
The signature is self-contained.

## Integration points
Because the type is abstract, callers cannot depend on the reference-cell implementation directly, only on uniqueness and identity comparison. This makes it safe for multiple graph modules to share the utility.

## Risks
Abstractness hides the representation but not the requirement that callers store marks in mutable state. Forgetting to reset or replace marks can cause stale reachability results.

## Test/build signals
This interface is validated indirectly by traversal-heavy modules. The comments are the main behavioral specification.
