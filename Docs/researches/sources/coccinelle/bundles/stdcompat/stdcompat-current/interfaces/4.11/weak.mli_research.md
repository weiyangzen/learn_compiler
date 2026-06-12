# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/weak.mli

## Purpose
This interface defines weak references and GC-sensitive storage for the OCaml 4.11 compatibility surface shipped under `stdcompat-current`. The signature is configuration-heavy: callers typically supply comparison, hashing, or formatting behavior and then work through the resulting specialized module or callback pipeline.

## Important APIs/Data Structures
- Types/data carriers: `data`, `t`.
- Nested modules/functors: `S`, `Make`.
- Representative entry points: `create`, `add`, `remove`, `find`, `mem`, `iter`, `fold`, `blit`, `set`, `get`.

## Control Flow
Control flow starts with configuration: callers instantiate a functor or satisfy a module type such as an ordering, hashing, or backend contract. Once specialized, the resulting module exposes ordinary query/update/traversal functions, so runtime flow is caller-driven after the initial setup phase.

## Dependencies
Direct signature references mention `S`, `Make`, `H`, `Hashtbl`, `HashedType`.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.11 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Most callers will consume these declarations transitively through business logic, libraries, or compiler components that expect the standard OCaml API shape.

## Risks
The surface includes runtime-sensitive or potentially unsafe capabilities, so incorrect use can lead to non-portable behavior, GC surprises, broken invariants, or hard-to-debug crashes. The API exposes mutation or hidden state, which raises ordering, aliasing, and reentrancy concerns compared with purely functional modules. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/weak.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 2 type(s), 1 module type(s), 1 submodule/functor declaration(s), 20 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
