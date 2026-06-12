# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/either.mli

## Purpose
This interface defines left/right sum-type representation with dispatch helpers for the OCaml 4.12 compatibility surface shipped under `stdcompat-current`. 

## Important APIs/Data Structures
- Types/data carriers: `t`.
- Representative entry points: `iter`, `fold`, `map`, `compare`, `equal`, `left`, `right`, `is_left`, `is_right`, `find_left`.

## Control Flow
Most orchestration is traversal-based. Callers hand callbacks into functions such as `iter`, `fold`, `map`, or related combinators, and the module drives evaluation over elements, bytes, characters, or aggregated values. Any mutation visible in this interface is explicit through `set`, `add`, `remove`, `push`, `pop`, or similarly named operations.

## Dependencies
Direct signature references mention `Left`, `Right`.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.12 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Most callers will consume these declarations transitively through business logic, libraries, or compiler components that expect the standard OCaml API shape.

## Risks
Most risk is semantic drift across OCaml versions: even stable-looking pure helpers can change edge-case behavior, formatting details, or exception semantics between compatibility layers. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/either.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 1 type(s), 14 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
