# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/genlex.mli

## Purpose
This interface defines generic lexical analysis from character streams for the OCaml 4.12 compatibility surface shipped under `stdcompat-current`. The exported surface is shaped around staged producer/consumer pipelines rather than a single scalar computation.

## Important APIs/Data Structures
- Types/data carriers: `token`.
- Representative entry points: `make_lexer`.

## Control Flow
The module participates in a staged parsing pipeline. Upstream code feeds character or token sources into buffers/streams, downstream code advances through incremental reads, and exceptional control flow is part of the contract for malformed input or parser failure. Because this is an `.mli`, exact parser state transitions are inferred from the exposed buffer, position, and stream operations rather than from implementation internals.

## Dependencies
Direct signature references mention `Kwd`, `Ident`, `Int`, `Float`, `String`, `Char`, `Stream`. Several dependencies are protocol-level rather than concrete: format strings, channels, buffers, and parser/lexer positions have to agree across module boundaries.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.12 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. These interfaces are typically wired into compiler, parser-generator, or DSL front ends where token sources, positions, and parser runtime state must compose cleanly.

## Risks
Most risk is semantic drift across OCaml versions: even stable-looking pure helpers can change edge-case behavior, formatting details, or exception semantics between compatibility layers. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/genlex.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 1 type(s), 1 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
