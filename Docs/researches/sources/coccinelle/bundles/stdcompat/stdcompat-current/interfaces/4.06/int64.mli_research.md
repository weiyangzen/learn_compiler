# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/int64.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Int64`. Defines 64-bit integer arithmetic, bitwise operations, conversions, and formatting/parsing helpers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 13 values, 24 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `zero`, `one`, `minus_one`, `succ`, `pred`, `abs`, `max_int`, `min_int`, `lognot`, and `of_string_opt`.

## Control Flow
Arithmetic and conversion functions are pure and typically compose in numeric pipelines where overflow semantics match fixed-width 64-bit runtime behavior.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. runtime primitives: `%int64_neg`, `%int64_add`, `%int64_sub`, `%int64_mul`, `%int64_div`, `%int64_mod`, `%int64_and`, and `%int64_or`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with binary protocols, file formats, hashing/serialization logic, and code that needs 64-bit arithmetic portability.

## Risks
Callers must account for fixed-width overflow/truncation and conversion edge cases, especially on 32-bit-adjacent integration points.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Int64` signature for the `4.06` directory.
- Surface metrics for regression spotting: 1 type declarations, 13 values, 24 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
