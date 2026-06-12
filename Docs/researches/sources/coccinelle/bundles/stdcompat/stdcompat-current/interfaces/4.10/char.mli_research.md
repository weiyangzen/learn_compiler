# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/char.mli

## Purpose
`char.mli` is the OCaml 4.10 signature snapshot for `Char` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. The emphasis is on reusable value-level operations over a built-in type, so the signature defines the stable vocabulary that compatibility consumers expect.

## Important APIs/data structures
Key type declarations include `t = char`, which define the module's main data model. Notable exported operations include `code`, `chr`, `escaped`, `lowercase`, `uppercase`, `lowercase_ascii`, `uppercase_ascii`, `compare`.

## Control flow
This is a declarative interface, so execution order is not implemented here. The file instead groups declarations by lifecycle concerns, which shows how clients are expected to construct values, pass them across module boundaries, and observe results.

## Dependencies
The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.10`-specific public face of `Char`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names. Low-level externals couple the contract to OCaml runtime details, so portability and backend changes are a maintenance risk.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/char.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. External bindings imply that successful builds must link the expected OCaml runtime primitives or C stubs for this compiler line. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
