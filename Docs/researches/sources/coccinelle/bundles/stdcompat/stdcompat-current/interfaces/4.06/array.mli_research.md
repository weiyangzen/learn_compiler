# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/array.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Array`. Defines fixed-length mutable array operations, traversal, construction, and sorting for polymorphic arrays. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 0 type declarations, 27 values, 8 externals, 0 exceptions, and 1 module/module-type declarations.
- Key declared types: none beyond builtins are introduced directly in this signature.
- Key callable entry points: `make_float`, `init`, `make_matrix`, `create_matrix`, `append`, `concat`, `sub`, `copy`, `fill`, and `blit`.
- Higher-level abstraction hooks: `Floatarray`.

## Control Flow
Typical flow is allocate/init, mutate by index or bulk blit/fill, then traverse or sort in place; the signature also exposes unsafe fast paths for callers already enforcing bounds.

## Dependencies
- signature-visible module references: `Array`. runtime primitives: `%array_length`, `%array_safe_get`, `%array_safe_set`, `caml_make_vect`, `caml_make_float_vect`, `%array_unsafe_get`, `%array_unsafe_set`, and `caml_floatarray_create`. deprecation markers present: 3. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with generic collection code, polymorphic comparison/sorting callbacks, and low-level runtime primitives for efficient storage access.

## Risks
Primary risks are bounds failures, aliasing from shared mutable arrays, and misuse of `unsafe_*` or in-place sort/update operations.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Array` signature for the `4.06` directory.
- Surface metrics for regression spotting: 0 type declarations, 27 values, 8 externals, 0 exceptions, and 1 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and functor/module abstractions present.
