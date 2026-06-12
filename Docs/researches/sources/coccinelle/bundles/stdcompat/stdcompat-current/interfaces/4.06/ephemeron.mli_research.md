# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/ephemeron.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Ephemeron`. Defines ephemeron tables and kernels for GC-sensitive associations whose reachability depends on key liveness. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 24 type declarations, 46 values, 0 externals, 0 exceptions, and 8 module/module-type declarations.
- Key declared types: `key`, `'a t`, `key`, `'a t`, `('k, 'd) t`, `key`, `'a t`, and `key`.
- Key callable entry points: `create`, `clear`, `reset`, `copy`, `add`, `remove`, `find`, `find_opt`, `find_all`, and `replace`.
- Higher-level abstraction hooks: `S`, `SeededS`, `K1`, `Make`, `MakeSeeded`, `K2`, `Kn`, and `GenHashTable`.

## Control Flow
Operations revolve around creating a kernel/table, associating keys and data, querying live associations, and allowing GC reachability to invalidate entries asynchronously.

## Dependencies
- signature-visible module references: `Hashtbl`, `H1`, and `H2`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with memoization tables, caches, and runtime metadata that must not pin keys in memory.

## Risks
GC-sensitive semantics are inherently non-local, so stale expectations about entry lifetime or traversal stability are the main risk.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Ephemeron` signature for the `4.06` directory.
- Surface metrics for regression spotting: 24 type declarations, 46 values, 0 externals, 0 exceptions, and 8 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and functor/module abstractions present.
