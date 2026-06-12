# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/weak.mli

## Purpose
Defines weak arrays and related GC-sensitive storage primitives that do not strongly retain their elements. This `weak` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`, `data`.
- Module and functor surface: `S`, `Make`.
- Representative values/functions: `create`, `length`, `set`, `get`, `get_copy`, `check`, `fill`, `blit`, `clear`, `merge`, `add`, `remove`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
Calls here usually bracket runtime effects: initialize or register state, invoke low-level primitives, then observe runtime-managed outputs such as backtraces, GC stats, serialized values, or domain execution results.

## Dependencies
- Explicit module references in the signature: `Hashtbl`, `H`.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It integrates closely with OCaml runtime services, so callers often combine it with exception handling, GC control, serialization, or foreign/runtime hooks. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Weak references are GC-timing-sensitive, so tests can be flaky unless they deliberately trigger collections and avoid accidental strong retention.
- The exposed surface includes stateful or low-level behavior that is hard to validate by type checking alone; runtime tests need to cover exceptional paths and resource/liveness concerns.

## Test/Build Signals
- Signature inventory from this file: `2` type declarations, `1` module types, `1` modules/functors, `20` `val` items, `0` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
