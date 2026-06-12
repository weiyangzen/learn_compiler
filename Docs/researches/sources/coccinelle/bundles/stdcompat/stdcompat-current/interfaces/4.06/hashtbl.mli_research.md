# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.06/hashtbl.mli

## Purpose
This file is the OCaml 4.06 stdcompat signature snapshot for `Hashtbl`. Defines mutable hash tables, seeded hash customization, and functors for typed table construction. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 10 type declarations, 22 values, 0 externals, 0 exceptions, and 6 module/module-type declarations.
- Key declared types: `('a, 'b) t`, `statistics`, `key`, `'a t`, `key`, `'a t`, `key`, and `'a t`.
- Key callable entry points: `create`, `clear`, `reset`, `copy`, `add`, `find`, `find_opt`, `find_all`, `mem`, and `remove`.
- Higher-level abstraction hooks: `HashedType`, `S`, `SeededHashedType`, `SeededS`, `Make`, and `MakeSeeded`.

## Control Flow
The exposed lifecycle is create/reset, add/replace/remove bindings, query membership or lookup, then iterate/fold/stat over the mutable bucket structure.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with memoization, symbol tables, caches, and functorized modules that need caller-defined hashing/equality.

## Risks
Lookups can raise, iteration order is not stable, and hash randomization changes reproducibility; mutable updates also complicate aliasing.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Hashtbl` signature for the `4.06` directory.
- Surface metrics for regression spotting: 10 type declarations, 22 values, 0 externals, 0 exceptions, and 6 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and functor/module abstractions present.
