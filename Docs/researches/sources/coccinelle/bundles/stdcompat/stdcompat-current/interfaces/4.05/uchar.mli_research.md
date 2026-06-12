# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/uchar.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Uchar`. Defines Unicode scalar value representation plus comparisons and conversion helpers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 15 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `min`, `max`, `succ`, `pred`, `is_valid`, `of_int`, `unsafe_of_int`, `to_int`, `is_char`, and `of_char`.

## Control Flow
The API is mostly pure constructors/comparators around Unicode scalar values, often serving as glue between text-decoding layers and Unicode-aware consumers.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with Unicode-aware text processing and libraries that must represent scalar values independently of UTF encodings.

## Risks
Correctness depends on separating scalar values from encoded byte sequences; invalid-code-point handling is the key edge.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Uchar` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 15 values, 0 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
