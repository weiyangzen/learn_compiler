# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.04/lazy.mli

## Purpose
This file is the OCaml 4.04 stdcompat signature snapshot for `Lazy`. Defines deferred computations, forcing semantics, and inspection helpers for lazy values. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 7 values, 1 externals, 1 exceptions, and 0 module/module-type declarations.
- Key declared types: `'a t`.
- Key callable entry points: `force_val`, `from_fun`, `from_val`, `is_val`, `lazy_from_fun`, `lazy_from_val`, `lazy_is_val`, and `force`.
- Exceptions surfaced directly by the interface: `Undefined`.

## Control Flow
Execution is deferred until `force`-style operations run; after forcing, the lazy cell transitions from suspended computation to cached value or stored exception.

## Dependencies
- signature-visible module references: `Lazy`. runtime primitives: `%lazy_force`. deprecation markers present: 3. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with on-demand computation, memoization, stream-like abstractions, and recursive module initialization patterns.

## Risks
Forcing can raise and cache exceptions, and re-entrant forcing or hidden side effects can make evaluation order difficult to reason about.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Lazy` signature for the `4.04` directory.
- Surface metrics for regression spotting: 1 type declarations, 7 values, 1 externals, 1 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and no nested functor/module abstractions exposed.
