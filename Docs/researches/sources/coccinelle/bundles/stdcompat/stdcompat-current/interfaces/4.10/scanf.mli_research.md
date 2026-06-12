# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/scanf.mli

## Purpose
This interface defines formatted input scanning over strings, channels, and custom character sources for the OCaml 4.10 compatibility surface shipped under `stdcompat-current`. The exported surface is shaped around staged producer/consumer pipelines rather than a single scalar computation.

## Important APIs/Data Structures
- Types/data carriers: `in_channel`, `scanbuf`, `file_name`, `scanner`.
- Nested modules/functors: `Scanning`.
- Representative entry points: `open_in`, `close_in`, `from_string`, `from_channel`, `from_function`, `scanf`, `sscanf`, `bscanf`, `fscanf`, `kscanf`.
- Exceptions/signals: `Scan_failure`.

## Control Flow
Control flow is scanner-driven. Callers create or receive a `Scanning.in_channel`, pass a typed format string to `scanf`/`sscanf`/`bscanf`, and optionally route failures through continuation-style entry points such as `kscanf` or `ksscanf`. Input production can come from files, strings, functions, or channels, so the signature supports both direct I/O and embedded parsers.

## Dependencies
Direct signature references mention `Scanning`, `Stdlib`, `Scan_failure`. Several dependencies are protocol-level rather than concrete: format strings, channels, buffers, and parser/lexer positions have to agree across module boundaries.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.10 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. It also integrates directly with I/O channels, buffers, strings, and typed format values, making it part of formatting/scanning pipelines rather than an isolated utility API.

## Risks
The API exposes mutation or hidden state, which raises ordering, aliasing, and reentrancy concerns compared with purely functional modules. Explicit exceptions such as `Scan_failure` are part of the contract; callers need failure-path coverage, not just happy-path tests. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.10/scanf.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 4 type(s), 1 submodule/functor declaration(s), 24 value/external declaration(s), 1 exception declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
