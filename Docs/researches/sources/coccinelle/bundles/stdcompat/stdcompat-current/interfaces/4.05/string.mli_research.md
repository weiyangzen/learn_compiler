# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/string.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `String`. Defines immutable string operations, traversal, searching, escaping, and conversions. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 35 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `make`, `init`, `copy`, `sub`, `fill`, `blit`, `concat`, `iter`, `iteri`, and `map`.

## Control Flow
Data stays immutable; callers derive substrings, transformed copies, search results, or iterated observations without mutating the original string.

## Dependencies
- signature-visible module references: `Bytes` and `String`. runtime primitives: `%string_length`, `%string_safe_get`, `%string_safe_set`, `caml_create_string`, `%string_unsafe_get`, and `%string_unsafe_set`. deprecation markers present: 10. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with nearly every text-processing path, compiler source handling, and protocol/string formatting layer.

## Risks
Substring bounds, encoding assumptions, and accidental quadratic copying in transformation pipelines are the main hazards.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `String` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 35 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and no nested functor/module abstractions exposed.
