# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/stream.mli

## Purpose
This interface defines lazy token streams and parser-facing stream operations for the OCaml 4.11 compatibility surface shipped under `stdcompat-current`. The exported surface is shaped around staged producer/consumer pipelines rather than a single scalar computation.

## Important APIs/Data Structures
- Representative entry points: `empty`, `iter`, `of_list`, `from`, `of_string`, `of_bytes`, `of_channel`, `next`, `peek`, `junk`.
- Exceptions/signals: `Failure`, `Error`.

## Control Flow
The module participates in a staged parsing pipeline. Upstream code feeds character or token sources into buffers/streams, downstream code advances through incremental reads, and exceptional control flow is part of the contract for malformed input or parser failure. Because this is an `.mli`, exact parser state transitions are inferred from the exposed buffer, position, and stream operations rather than from implementation internals.

## Dependencies
Direct signature references mention `Failure`, `Error`. Several dependencies are protocol-level rather than concrete: format strings, channels, buffers, and parser/lexer positions have to agree across module boundaries.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.11 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. These interfaces are typically wired into compiler, parser-generator, or DSL front ends where token sources, positions, and parser runtime state must compose cleanly.

## Risks
The API exposes mutation or hidden state, which raises ordering, aliasing, and reentrancy concerns compared with purely functional modules. Explicit exceptions such as `Failure`, `Error` are part of the contract; callers need failure-path coverage, not just happy-path tests. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.11/stream.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 21 value/external declaration(s), 2 exception declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
