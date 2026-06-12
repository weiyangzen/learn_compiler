# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/float.mli

## Purpose
`float.mli` is the OCaml 4.09 signature snapshot for `Float` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. The emphasis is on reusable value-level operations over a built-in type, so the signature defines the stable vocabulary that compatibility consumers expect.

## Important APIs/data structures
Key type declarations include `fpclass = fpclass`, `t = float`, `t = floatarray`, which define the module's main data model. Notable exported operations include `zero`, `one`, `minus_one`, `neg`, `add`, `sub`, `mul`, `div`. Nested module contracts such as `Array`, `ArrayLabels` structure the public API.

## Control flow
The interface advertises a lazy traversal style: values are produced or consumed through `Seq.t`, so downstream control flow is expected to be pull-based and incremental rather than eager.

## Dependencies
Direct signature references tie this module to `Seq`. Those references show dependencies on sibling stdlib abstractions such as `Seq`. External declarations also reveal dependencies on the OCaml runtime primitives and C stubs that back low-level operations. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Float`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. Integration also happens through referenced modules such as `Seq`, which means callers usually compose this interface with those companion modules rather than using it in isolation. Nested modules `Array`, `ArrayLabels` provide additional hooks for downstream code generation or typed instantiation. The API includes adapters that bridge this module to broader runtime pipelines such as sequences, buffers, lexers, or command-line processing.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Low-level externals couple the contract to OCaml runtime details, so portability and backend changes are a maintenance risk. Unsafe or representation-level functions advertise escape hatches that can violate invariants outside the type system.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/float.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. External bindings imply that successful builds must link the expected OCaml runtime primitives or C stubs for this compiler line. Referenced companion modules indicate that interface consistency across the sibling snapshot matters for successful type-checking. The public API is rich enough to support focused compile-time or unit-style compatibility tests that instantiate the types and exercise the main combinators.
