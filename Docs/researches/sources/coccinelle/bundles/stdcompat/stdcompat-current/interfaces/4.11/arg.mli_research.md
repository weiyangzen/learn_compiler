# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/arg.mli

## Purpose
This interface defines command-line specification and argument parsing for the OCaml 4.11 compatibility surface shipped under `stdcompat-current`. 

## Important APIs/Data Structures
- Types/data carriers: `spec`, `key`, `doc`, `usage_msg`, `anon_fun`.
- Representative entry points: `parse`, `parse_dynamic`, `parse_argv`, `parse_argv_dynamic`, `parse_and_expand_argv_dynamic`, `parse_expand`, `usage`, `usage_string`, `align`, `current`.
- Exceptions/signals: `Help`, `Bad`.

## Control Flow
No hidden scheduler or protocol is visible from the signature. Call flow is synchronous and caller-directed around the exported values, with any notable branching encoded either in sum types, option/result return values, or explicitly declared exceptions.

## Dependencies
Direct signature references mention `Unit`, `Bool`, `Set`, `Clear`, `String`, `Set_string`, `Int`, `Set_int`.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.11 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Most callers will consume these declarations transitively through business logic, libraries, or compiler components that expect the standard OCaml API shape.

## Risks
Explicit exceptions such as `Help`, `Bad` are part of the contract; callers need failure-path coverage, not just happy-path tests. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/arg.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 5 type(s), 14 value/external declaration(s), 2 exception declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
