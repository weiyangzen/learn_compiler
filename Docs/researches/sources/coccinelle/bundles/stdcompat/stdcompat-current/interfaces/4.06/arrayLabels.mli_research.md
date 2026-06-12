# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/arrayLabels.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `ArrayLabels`. Provides the labeled-argument array API variant so callers can use the same array operations with named parameters. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 27 values, 8 externals, 0 exceptions, and 1 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `init`, `make_matrix`, `create_matrix`, `append`, `concat`, `sub`, `copy`, `fill`, `blit`, and `to_list`.
- Higher-level abstraction hooks: `Floatarray`.

## Control Flow
The operational flow matches `Array`, but labeled parameters make source/destination and index roles explicit in multi-argument calls such as `sub`, `fill`, and `blit`.

## Dependencies
- signature-visible module references: `Array`. runtime primitives: `%array_length`, `%array_safe_get`, `%array_safe_set`, `caml_make_vect`, `caml_make_float_vect`, `%array_unsafe_get`, `%array_unsafe_set`, and `caml_floatarray_create`. deprecation markers present: 3. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with callers that want `Array` semantics but stricter call-site readability through labels.

## Risks
Risks mirror `Array`, with the additional expectation that labels stay aligned with stdlib conventions for compatibility.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `ArrayLabels` signature for the `4.06` directory.
- Surface metrics for regression spotting: 0 type declarations, 27 values, 8 externals, 0 exceptions, and 1 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and functor/module abstractions present.
