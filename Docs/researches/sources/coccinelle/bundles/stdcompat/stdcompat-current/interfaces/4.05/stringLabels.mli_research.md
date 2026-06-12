# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/stringLabels.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `StringLabels`. Provides the labeled-argument `String` API variant for slicing, searching, and bulk string operations. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 35 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `t`.
- Key callable entry points: `make`, `init`, `copy`, `sub`, `fill`, `blit`, `concat`, `iter`, `iteri`, and `map`.

## Control Flow
Flow matches `String`, with labeled offsets and lengths clarifying substring/search operations.

## Dependencies
- signature-visible module references: `BytesLabels` and `String`. runtime primitives: `%string_length`, `%string_safe_get`, `%string_safe_set`, `caml_create_string`, `%string_unsafe_get`, and `%string_unsafe_set`. deprecation markers present: 9. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with text-heavy codebases that want label clarity for substring and search operations.

## Risks
The immutable semantics are safe, but callers still face bounds, encoding, and copying-cost pitfalls.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `StringLabels` signature for the `4.05` directory.
- Surface metrics for regression spotting: 1 type declarations, 35 values, 8 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and no nested functor/module abstractions exposed.
