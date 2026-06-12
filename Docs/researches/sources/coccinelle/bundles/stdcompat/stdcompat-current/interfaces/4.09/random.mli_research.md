# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/random.mli

## Purpose
`random.mli` is the OCaml 4.09 signature snapshot for `Random` inside `stdcompat`, exposing the compatibility surface that downstream code can compile against without inspecting an implementation file. The exposed nested modules and abstract types show that this file is a contract boundary rather than just a flat list of helper functions.

## Important APIs/data structures
Key type declarations include `t`, which define the module's main data model. Notable exported operations include `init`, `full_init`, `self_init`, `bits`, `int`, `int32`, `nativeint`, `int64`. Nested module contracts such as `State` structure the public API.

## Control flow
This is a declarative interface, so execution order is not implemented here. The file instead groups declarations by lifecycle concerns, which shows how clients are expected to construct values, pass them across module boundaries, and observe results.

## Dependencies
Direct signature references tie this module to `Int32`, `Nativeint`, `Int64`, `State`. The same module is versioned alongside `4.09, 4.10`, so build-time selection depends on which compiler interface snapshot `stdcompat` chooses.

## Integration points
This file integrates into `stdcompat` as the `4.09`-specific public face of `Random`, allowing consumers to compile against a normalized standard-library API even when upstream OCaml releases differ. Integration also happens through referenced modules such as `Int32`, `Nativeint`, `Int64`, `State`, which means callers usually compose this interface with those companion modules rather than using it in isolation. Nested modules `State` provide additional hooks for downstream code generation or typed instantiation.

## Risks
Because this is a compatibility interface, even small signature drift can break downstream builds that expect exact type shapes or value names.

## Test/build signals
The primary build signal is the path itself: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.09/random.mli` sits under a versioned `interfaces` snapshot, so the file is meant to participate in compiler-version compatibility selection rather than standalone execution. Referenced companion modules indicate that interface consistency across the sibling snapshot matters for successful type-checking. There are no inline test hooks or build scripts in the file, so validation is likely indirect through packages that compile against this signature.
