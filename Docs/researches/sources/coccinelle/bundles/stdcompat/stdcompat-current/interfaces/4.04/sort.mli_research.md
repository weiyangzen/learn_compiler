# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.04/sort.mli

## Purpose
This file is the OCaml 4.04 stdcompat signature snapshot for `Sort`. Defines standalone sorting primitives that can be reused by the standard-library compatibility layer. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 3 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `list`, `array`, and `merge`.

## Control Flow
This module exposes comparator-driven ordering routines that rearrange existing data structures according to caller-provided comparison functions.

## Dependencies
- signature-visible module references: `List` and `Array`. deprecation markers present: 3. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates underneath collection modules or standalone ordering-heavy algorithms that want shared sorting behavior.

## Risks
Comparator correctness and stability expectations are the main correctness risks, especially if callers assume a stronger contract than the signature exposes.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Sort` signature for the `4.04` directory.
- Surface metrics for regression spotting: 0 type declarations, 3 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, deprecations present, and no nested functor/module abstractions exposed.
