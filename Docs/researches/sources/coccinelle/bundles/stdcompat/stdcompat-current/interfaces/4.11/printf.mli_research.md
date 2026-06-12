# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/printf.mli

## Purpose
This interface defines typed formatted output combinators over strings, buffers, and channels for the OCaml 4.11 compatibility surface shipped under `stdcompat-current`. The exported surface is shaped around staged producer/consumer pipelines rather than a single scalar computation.

## Important APIs/Data Structures
- Representative entry points: `kprintf`, `printf`, `sprintf`, `fprintf`, `eprintf`, `bprintf`, `ifprintf`, `ibprintf`, `kfprintf`, `ikfprintf`.

## Control Flow
Control flow is format-driven and continuation-friendly. A typed format value determines how arguments are consumed, while sinks such as channels, buffers, strings, and higher-order continuations (`kprintf`, `ksprintf`, `kfprintf`) decide where rendered output goes next.

## Dependencies
Direct signature references mention `Buffer`. Several dependencies are protocol-level rather than concrete: format strings, channels, buffers, and parser/lexer positions have to agree across module boundaries.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.11 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. It also integrates directly with I/O channels, buffers, strings, and typed format values, making it part of formatting/scanning pipelines rather than an isolated utility API.

## Risks
The API exposes mutation or hidden state, which raises ordering, aliasing, and reentrancy concerns compared with purely functional modules. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/printf.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 13 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
