# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/arrayLabels.mli

## Purpose
This interface defines labelled array operations mirroring `Array` for the OCaml 4.12 compatibility surface shipped under `stdcompat-current`. The interface is mostly about representing, traversing, and transforming data collections in a reusable way.

## Important APIs/Data Structures
- Nested modules/functors: `Floatarray`.
- Representative entry points: `make`, `create`, `init`, `mem`, `iter`, `map`, `mapi`, `concat`, `append`, `sub`.

## Control Flow
Most orchestration is traversal-based. Callers hand callbacks into functions such as `iter`, `fold`, `map`, or related combinators, and the module drives evaluation over elements, bytes, characters, or aggregated values. Any mutation visible in this interface is explicit through `set`, `add`, `remove`, `push`, `pop`, or similarly named operations.

## Dependencies
Direct signature references mention `Seq`, `Floatarray`. The labelled variants are especially coupled to their unlabelled stdlib counterparts because they preserve semantics while changing call-site ergonomics.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.12 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. The integration value is mostly ergonomic: other modules open or reference this namespace to get the same operations with labelled arguments or consolidated exports.

## Risks
The API exposes mutation or hidden state, which raises ordering, aliasing, and reentrancy concerns compared with purely functional modules. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/arrayLabels.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 1 submodule/functor declaration(s), 40 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
