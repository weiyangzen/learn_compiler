# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/filename.mli

## Purpose
This interface defines filesystem-path construction, decomposition, and temporary-file helpers for the OCaml 4.11 compatibility surface shipped under `stdcompat-current`. 

## Important APIs/Data Structures
- Representative entry points: `concat`, `current_dir_name`, `parent_dir_name`, `dir_sep`, `is_relative`, `is_implicit`, `check_suffix`, `chop_suffix`, `chop_suffix_opt`, `extension`.

## Control Flow
No hidden scheduler or protocol is visible from the signature. Call flow is synchronous and caller-directed around the exported values, with any notable branching encoded either in sum types, option/result return values, or explicitly declared exceptions.

## Dependencies
Direct signature references mention mostly built-in types and compiler primitives.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.11 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Most callers will consume these declarations transitively through business logic, libraries, or compiler components that expect the standard OCaml API shape.

## Risks
Most risk is semantic drift across OCaml versions: even stable-looking pure helpers can change edge-case behavior, formatting details, or exception semantics between compatibility layers. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/filename.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 22 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
