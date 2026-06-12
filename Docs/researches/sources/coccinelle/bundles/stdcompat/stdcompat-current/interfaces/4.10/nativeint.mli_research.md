# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/nativeint.mli

## Purpose
`nativeint.mli` is the OCaml 4.10 signature snapshot for `Nativeint` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. The emphasis is on reusable value-level operations over a built-in type, so the signature defines the stable vocabulary that compatibility consumers expect.

## Important APIs/data structures
Key type declarations include `t = nativeint`, which define the module's main data model. Notable exported operations include `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`.

## Control flow
This is a declarative interface, so execution order is not implemented here. The file instead groups declarations by lifecycle concerns, which shows how clients are expected to construct values, pass them across module boundaries, and observe results.

## Dependencies
External declarations also reveal dependencies on the OCaml runtime primitives and C stubs that back low-level operations. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.10`-specific public face of `Nativeint`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Low-level externals couple the contract to OCaml runtime details, so portability and backend changes are a maintenance risk.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/nativeint.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. External bindings imply that successful builds must link the expected OCaml runtime primitives or C stubs for this compiler line. The public API is rich enough to support focused compile-time or unit-style compatibility tests that instantiate the types and exercise the main combinators.
