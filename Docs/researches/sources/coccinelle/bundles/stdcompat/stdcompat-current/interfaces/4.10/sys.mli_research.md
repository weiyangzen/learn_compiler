# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/sys.mli

## Purpose
This interface defines process, platform, and runtime-environment queries for the OCaml 4.10 compatibility surface shipped under `stdcompat-current`. The signature is configuration-heavy: callers typically supply comparison, hashing, or formatting behavior and then work through the resulting specialized module or callback pipeline.

## Important APIs/Data Structures
- Types/data carriers: `backend_type`, `signal_behavior`, `t`.
- Nested modules/functors: `Non_immediate`, `Immediate`, `Immediate64`, `Make`.
- Representative entry points: `remove`, `executable_name`, `getenv_opt`, `interactive`, `os_type`, `backend_type`, `unix`, `win32`, `cygwin`, `word_size`.
- Exceptions/signals: `Break`.

## Control Flow
Control flow starts with configuration: callers instantiate a functor or satisfy a module type such as an ordering, hashing, or backend contract. Once specialized, the resulting module exposes ordinary query/update/traversal functions, so runtime flow is caller-driven after the initial setup phase.

## Dependencies
Direct signature references mention `Native`, `Bytecode`, `Other`, `Signal_default`, `Signal_ignore`, `Signal_handle`, `Break`, `Immediate64`.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.10 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Callers integrate it close to runtime boundaries, so misuse can affect global process behavior, memory semantics, serialization formats, or exception visibility outside a local module.

## Risks
The surface includes runtime-sensitive or potentially unsafe capabilities, so incorrect use can lead to non-portable behavior, GC surprises, broken invariants, or hard-to-debug crashes. Explicit exceptions such as `Break` are part of the contract; callers need failure-path coverage, not just happy-path tests. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/sys.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 3 type(s), 2 module type(s), 2 submodule/functor declaration(s), 63 value/external declaration(s), 1 exception declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
