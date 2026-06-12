# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/hashtbl.mli

## Purpose
`hashtbl.mli` is the OCaml 4.09 signature snapshot for `Hashtbl` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. The file is primarily about container contracts: abstract storage types, mutating and query operations, and module functors that let callers instantiate keyed variants.

## Important APIs/data structures
Key type declarations include `('a, 'b) t`, `statistics`, `key`, `'a t`, `key = H.t`, which define the module's main data model. Notable exported operations include `create`, `clear`, `reset`, `copy`, `add`, `find`, `find_opt`, `find_all`. Nested module contracts such as `HashedType`, `S`, `Make`, `SeededHashedType`, `SeededS`, `MakeSeeded` structure the public API. Functorized entry points appear in the signature through `functor (H : HashedType)`, `functor (H : SeededHashedType)`. Referenced external module types like `Seq`, `H` indicate which companion abstractions callers must compose with.

## Control flow
No implementation flow is present, but the API shape implies a container lifecycle: create or clear a table-like structure, update entries through add/remove or replace, then traverse or fold the accumulated bindings. The functor sections show that instantiation precedes use for typed key spaces.

## Dependencies
Direct signature references tie this module to `Seq`, `H`. Those references show dependencies on sibling stdlib abstractions such as `Seq`. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Hashtbl`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. Integration also happens through referenced modules such as `Seq`, `H`, which means callers usually compose this interface with those companion modules rather than using it in isolation. Nested modules `HashedType`, `S`, `Make`, `SeededHashedType`, `SeededS` provide additional hooks for downstream code generation or typed instantiation. The API includes adapters that bridge this module to broader runtime pipelines such as sequences, buffers, lexers, or command-line processing.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Functorized consumers must supply consistent hashing, equality, or ordering modules; mistakes there cause semantic bugs that the interface cannot prevent.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/hashtbl.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. Referenced companion modules indicate that interface consistency across the sibling snapshot matters for successful type-checking. The public API is rich enough to support focused compile-time or unit-style compatibility tests that instantiate the types and exercise the main combinators.
