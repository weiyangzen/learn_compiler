# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.04/random.mli

## Purpose
This file is the OCaml 4.04 stdcompat signature snapshot for `Random`. Defines pseudo-random number generation, seeding, and generator-state manipulation for ints, floats, and related distributions. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 15 values, 0 externals, 0 exceptions, and 1 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `init`, `full_init`, `self_init`, `bits`, `int`, `int32`, `nativeint`, `int64`, `float`, and `bool`.
- Higher-level abstraction hooks: `State`.

## Control Flow
Generators are initialized or seeded first, then sampled through module-level or state-specific functions that advance internal PRNG state on each draw.

## Dependencies
- signature-visible module references: `Int32`, `Nativeint`, `Int64`, and `State`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with simulations, randomized algorithms, test data generation, and any stateful sampling code.

## Risks
Reproducibility depends on seed handling, while shared global state can make tests flaky or couple unrelated randomized code.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Random` signature for the `4.04` directory.
- Surface metrics for regression spotting: 1 type declarations, 15 values, 0 externals, 0 exceptions, and 1 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and functor/module abstractions present.
