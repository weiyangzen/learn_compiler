# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/nativeint.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Nativeint`. Defines machine-word-sized integer arithmetic, bitwise operations, conversions, and formatting/parsing helpers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 14 values, 20 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `zero`, `one`, `minus_one`, `succ`, `pred`, `abs`, `size`, `max_int`, `min_int`, and `lognot`.

## Control Flow
Arithmetic and conversion functions are pure and model the host word size, making flow dependent on machine-width semantics when values cross module boundaries.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. runtime primitives: `%nativeint_neg`, `%nativeint_add`, `%nativeint_sub`, `%nativeint_mul`, `%nativeint_div`, `%nativeint_mod`, `%nativeint_and`, and `%nativeint_or`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with runtime/FFI code and low-level algorithms where machine-word-sized integers are the natural contract.

## Risks
Word-size dependence is the core hazard; serialized or protocol-facing uses can become non-portable across architectures.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Nativeint` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 14 values, 20 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
