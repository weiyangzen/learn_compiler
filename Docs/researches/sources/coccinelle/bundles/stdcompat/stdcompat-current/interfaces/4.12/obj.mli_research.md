# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/obj.mli

## Purpose
This interface defines unsafe runtime object inspection and mutation primitives for the OCaml 4.12 compatibility surface shipped under `stdcompat-current`. This is a runtime-facing surface, so it exposes environment and system hooks that can affect process-wide behavior.

## Important APIs/Data Structures
- Types/data carriers: `t`, `raw_data`, `obj_t`.
- Nested modules/functors: `Closure`, `Extension_constructor`, `Ephemeron`.
- Representative entry points: `create`, `length`, `is_block`, `double_field`, `set_double_field`, `first_non_constant_constructor_tag`, `last_non_constant_constructor_tag`, `lazy_tag`, `closure_tag`, `object_tag`.

## Control Flow
The signature suggests a lifecycle-oriented control flow: create/open a resource, mutate or consume it through explicit operations, then inspect, flush, or close it. Side effects are part of the public contract, so ordering matters even though implementation details are not visible here.

## Dependencies
Direct signature references mention `Int32`, `Closure`, `Extension_constructor`, `Ephemeron`.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.12 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Callers integrate it close to runtime boundaries, so misuse can affect global process behavior, memory semantics, serialization formats, or exception visibility outside a local module.

## Risks
The surface includes runtime-sensitive or potentially unsafe capabilities, so incorrect use can lead to non-portable behavior, GC surprises, broken invariants, or hard-to-debug crashes. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/obj.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 3 type(s), 3 submodule/functor declaration(s), 60 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
