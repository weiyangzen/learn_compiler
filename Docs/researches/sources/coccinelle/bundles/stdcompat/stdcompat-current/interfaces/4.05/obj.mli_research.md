# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/obj.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Obj`. Defines low-level runtime object inspection and mutation primitives that bypass the type system. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 3 type declarations, 39 values, 14 externals, 0 exceptions, and 1 module/module-type declarations.
- Key declared types: `t`, `obj_t`, and `t`.
- Key callable entry points: `is_block`, `double_field`, `set_double_field`, `first_non_constant_constructor_tag`, `last_non_constant_constructor_tag`, `lazy_tag`, `closure_tag`, `object_tag`, `infix_tag`, and `forward_tag`.
- Higher-level abstraction hooks: `Ephemeron`.

## Control Flow
Call flow is intentionally low level: inspect runtime tags/fields, coerce representations, and mutate blocks directly when implementing advanced runtime features.

## Dependencies
- signature-visible module references: `Int32` and `Marshal`. runtime primitives: `%identity`, `%obj_is_int`, `caml_obj_tag`, `%obj_size`, `caml_obj_reachable_words`, `%obj_field`, `%obj_set_field`, and `caml_obj_set_tag`. deprecation markers present: 3. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with runtime internals, serialization support, generic programming tricks, and other code that deliberately steps outside static typing.

## Risks
This is one of the highest-risk interfaces in the set because it can violate type safety, representation invariants, and GC assumptions.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Obj` signature for the `4.05` directory.
- Surface metrics for regression spotting: 3 type declarations, 39 values, 14 externals, 0 exceptions, and 1 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, deprecations present, and functor/module abstractions present.
