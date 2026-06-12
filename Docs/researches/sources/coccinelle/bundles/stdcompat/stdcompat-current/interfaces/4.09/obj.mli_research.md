# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/obj.mli

## Purpose
`obj.mli` is the OCaml 4.09 signature snapshot for `Obj` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. The exposed nested modules and abstract types show that this file is a contract boundary rather than just a flat list of helper functions.

## Important APIs/data structures
Key type declarations include `t`, `t = extension_constructor`, `obj_t = t`, which define the module's main data model. Notable exported operations include `repr`, `obj`, `magic`, `is_block`, `is_int`, `tag`, `size`, `reachable_words`. Nested module contracts such as `Extension_constructor`, `Ephemeron` structure the public API.

## Control flow
This is a declarative interface, so execution order is not implemented here. The file instead groups declarations by lifecycle concerns, which shows how clients are expected to construct values, pass them across module boundaries, and observe results.

## Dependencies
Direct signature references tie this module to `Int32`. External declarations also reveal dependencies on the OCaml runtime primitives and C stubs that back low-level operations. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Obj`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. Integration also happens through referenced modules such as `Int32`, which means callers usually compose this interface with those companion modules rather than using it in isolation. Nested modules `Extension_constructor`, `Ephemeron` provide additional hooks for downstream code generation or typed instantiation.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Low-level externals couple the contract to OCaml runtime details, so portability and backend changes are a maintenance risk. Unsafe or representation-level functions advertise escape hatches that can violate invariants outside the type system.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/obj.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. External bindings imply that successful builds must link the expected OCaml runtime primitives or C stubs for this compiler line. Referenced companion modules indicate that interface consistency across the sibling snapshot matters for successful type-checking. The public API is rich enough to support focused compile-time or unit-style compatibility tests that instantiate the types and exercise the main combinators.
