# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/ephemeron.mli

## Purpose
This interface defines GC-aware key/value structures whose reachability depends on keys for the OCaml 4.11 compatibility surface shipped under `stdcompat-current`. The signature is configuration-heavy: callers typically supply comparison, hashing, or formatting behavior and then work through the resulting specialized module or callback pipeline.

## Important APIs/Data Structures
- Types/data carriers: `key`, `t`, `equal`.
- Nested modules/functors: `S`, `SeededS`, `K1`, `Make`, `MakeSeeded`, `K2`, `Kn`, `GenHashTable`.
- Representative entry points: `create`, `add`, `remove`, `replace`, `find`, `mem`, `iter`, `fold`, `copy`, `clear`.

## Control Flow
Control flow starts with configuration: callers instantiate a functor or satisfy a module type such as an ordering, hashing, or backend contract. Once specialized, the resulting module exposes ordinary query/update/traversal functions, so runtime flow is caller-driven after the initial setup phase.

## Dependencies
Direct signature references mention `S`, `Hashtbl`, `Seq`, `SeededS`, `K1`, `Make`, `H`, `HashedType`.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.11 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Most callers will consume these declarations transitively through business logic, libraries, or compiler components that expect the standard OCaml API shape.

## Risks
The surface includes runtime-sensitive or potentially unsafe capabilities, so incorrect use can lead to non-portable behavior, GC surprises, broken invariants, or hard-to-debug crashes. The API exposes mutation or hidden state, which raises ordering, aliasing, and reentrancy concerns compared with purely functional modules. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/ephemeron.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 3 type(s), 2 module type(s), 6 submodule/functor declaration(s), 52 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
