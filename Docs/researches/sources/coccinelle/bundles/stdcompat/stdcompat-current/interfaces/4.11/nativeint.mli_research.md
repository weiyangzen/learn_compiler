# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/nativeint.mli

## Purpose
This interface defines machine-word integer arithmetic and bitwise operations for the OCaml 4.11 compatibility surface shipped under `stdcompat-current`. 

## Important APIs/Data Structures
- Types/data carriers: `t`.
- Representative entry points: `add`, `sub`, `compare`, `equal`, `zero`, `one`, `minus_one`, `unsigned_div`, `unsigned_rem`, `succ`.

## Control Flow
The signature suggests a lifecycle-oriented control flow: create/open a resource, mutate or consume it through explicit operations, then inspect, flush, or close it. Side effects are part of the public contract, so ordering matters even though implementation details are not visible here.

## Dependencies
Direct signature references mention mostly built-in types and compiler primitives.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.11 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Most callers will consume these declarations transitively through business logic, libraries, or compiler components that expect the standard OCaml API shape.

## Risks
Most risk is semantic drift across OCaml versions: even stable-looking pure helpers can change edge-case behavior, formatting details, or exception semantics between compatibility layers. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/nativeint.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 1 type(s), 38 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
