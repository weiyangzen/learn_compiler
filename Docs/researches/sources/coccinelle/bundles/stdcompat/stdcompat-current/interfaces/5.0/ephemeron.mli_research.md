# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.0/ephemeron.mli

## Purpose
Defines GC-aware tables whose bindings depend on key liveness, enabling cache-like structures without strong retention. This `ephemeron` interface is the OCaml `5.0` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `key`, `t`.
- Module and functor surface: `S`, `SeededS`, `K1`, `Make`, `MakeSeeded`, `Bucket`, `K2`, `Kn`.
- Representative values/functions: `create`, `clear`, `reset`, `copy`, `add`, `remove`, `find`, `find_opt`, `find_all`, `replace`, `mem`, `length`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Calls here usually bracket runtime effects: initialize or register state, invoke low-level primitives, then observe runtime-managed outputs such as backtraces, GC stats, serialized values, or domain execution results.

## Dependencies
- Explicit module references in the signature: `Hashtbl`, `Seq`, `H`, `H1`, `H2`.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.0`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates closely with OCaml runtime services, so callers often combine it with exception handling, GC control, serialization, or foreign/runtime hooks. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- GC-sensitive structures are hard to reason about in tests because reachability and collection timing are nondeterministic.
- The exposed surface includes stateful or low-level behavior that is hard to validate by type checking alone; runtime tests need to cover exceptional paths and resource/liveness concerns.

## Test/Build Signals
- Signature inventory from this file: `2` type declarations, `2` module types, `6` modules/functors, `20` `val` items, `0` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.0` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
