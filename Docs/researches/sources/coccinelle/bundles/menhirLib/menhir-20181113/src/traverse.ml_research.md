# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/traverse.ml

## Purpose
Implements reusable traversal infrastructure over Menhir's `IL` expression tree. The file supports both structure-preserving rewrites and accumulator-style scans, while also tracking variable bindings introduced by patterns.

## Important APIs/Data Structures
- `tabulate_defs : valdef list -> int * (string, int * valdef) Hashtbl.t` indexes value definitions by bound variable name.
- Virtual class `env` centralizes pattern traversal and environment extension through `pvar`.
- Virtual class `map` rewrites `IL.expr` trees and preserves node sharing via `NoChange`.
- Virtual class `fold` walks the same tree shape while threading an accumulator.

## Control Flow
`map#expr` and `fold#expr` dispatch on every `IL.expr` constructor, then recurse into child expressions, branches, fields, or bindings. Environment updates happen only when patterns introduce names, so function parameters, match branches, and let-bindings are traversed under extended environments.

## Dependencies
Depends directly on `IL`, `CodeBits`, and helper functions from `Misc`. It also relies on record fields such as `branchpat`, `branchbody`, and `valval` defined in the intermediate language.

## Integration Points
Other compiler passes can subclass `map` to rewrite expressions or subclass `fold` to collect information without re-implementing recursion. `tabulate_defs` is useful for later definition lookup and numbering passes.

## Risks
The implementation depends on exhaustive handling of every `IL.expr` form; new constructors must be added here or traversals silently become incomplete. The `NoChange`/physical-equality strategy is efficient, but callers must respect structural sharing assumptions.

## Test/Build Signals
No standalone tests appear in this file. It is core library infrastructure for Menhir source passes, so breakage would surface as compile failures or incorrect downstream transformations across many compiler stages.
