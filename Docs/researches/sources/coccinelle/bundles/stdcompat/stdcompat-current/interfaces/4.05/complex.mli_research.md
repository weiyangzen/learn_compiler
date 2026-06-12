# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/complex.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Complex`. Defines complex-number arithmetic, constants, and transcendental functions over record-based complex values. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 18 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `zero`, `one`, `i`, `neg`, `conj`, `add`, `sub`, `mul`, `inv`, and `div`.

## Control Flow
Complex values are constructed or deconstructed as records and then passed through arithmetic/comparison-style functions that return fresh values.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with numeric libraries and algorithms that need a stdlib-level complex representation.

## Risks
Numerical instability, branch cuts, and floating-point NaN/infinity behavior are the main correctness hazards.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Complex` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 18 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
