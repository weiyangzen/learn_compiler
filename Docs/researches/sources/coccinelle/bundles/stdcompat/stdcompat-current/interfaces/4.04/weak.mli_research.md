# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.04/weak.mli

## Purpose
This file is the OCaml 4.04 stdcompat signature snapshot for `Weak`. Defines weak arrays and weak hash structures whose elements do not keep referenced values alive for the GC. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 5 type declarations, 19 values, 0 externals, 0 exceptions, and 2 module/module-type declarations.
- Key declared types: `'a t`, `data`, `t`, `data`, and `t`.
- Key callable entry points: `create`, `length`, `set`, `get`, `get_copy`, `check`, `fill`, `blit`, `clear`, and `merge`.
- Higher-level abstraction hooks: `S` and `Make`.

## Control Flow
Operations create weak containers, set or inspect slots, and rely on the GC to clear references independently of caller-issued mutations.

## Dependencies
- signature-visible module references: `Hashtbl`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with caches, observer tables, and metadata side maps that must not prevent collection of primary objects.

## Risks
GC-cleared slots can disappear between observations, so callers must be robust against non-deterministic liveness.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Weak` signature for the `4.04` directory.
- Surface metrics for regression spotting: 5 type declarations, 19 values, 0 externals, 0 exceptions, and 2 module/module-type declarations.
- Explicit compatibility cues in the file: no runtime externals exposed, no deprecation attributes in this snapshot, and functor/module abstractions present.
