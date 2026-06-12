# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/complex.mli

## Purpose
`complex.mli` is the OCaml 4.10 signature snapshot for `Complex` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. The exposed nested modules and abstract types show that this file is a contract boundary rather than just a flat list of helper functions.

## Important APIs/data structures
Key type declarations include `t = {`, which define the module's main data model. Notable exported operations include `zero`, `one`, `i`, `neg`, `conj`, `add`, `sub`, `mul`.

## Control flow
This is a declarative interface, so execution order is not implemented here. The file instead groups declarations by lifecycle concerns, which shows how clients are expected to construct values, pass them across module boundaries, and observe results.

## Dependencies
The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.10`-specific public face of `Complex`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/complex.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. The public API is rich enough to support focused compile-time or unit-style compatibility tests that instantiate the types and exercise the main combinators.
