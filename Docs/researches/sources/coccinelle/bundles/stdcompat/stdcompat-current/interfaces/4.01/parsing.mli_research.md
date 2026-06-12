# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.01/parsing.mli

## Purpose
This file defines the public signature for the `parsing` interface snapshot for OCaml 4.01 exposed by `stdcompat`'s versioned interface bundle. Because it is an `.mli`, its main role is to freeze the callable surface and type shape that compatibility layers and downstream code can rely on without seeing implementation details. In this snapshot, `parsing` is primarily described through 14 value declarations, 2 type declarations.

## Important APIs/Data Structures
The signature exposes 2 type-level declarations, including `parser_env`, `parse_tables`. The operational surface is centered on value bindings like `symbol_start`, `symbol_end`, `rhs_start`, `rhs_end`, `symbol_start_pos`, `symbol_end_pos`, `rhs_start_pos`, `rhs_end_pos`. Exception signaling is part of the API via `Parse_error`, `YYexit`.

## Control Flow
There is no executable control flow in the interface itself; the visible flow is the sequence of public operations and the type constraints they impose on callers and implementers. Mutation-oriented entry points indicate a lifecycle that starts with construction or initialization, proceeds through updates, and ends with queries, resets, or serialization-style extraction. Exception declarations show that failure and parser/runtime exits are surfaced through the module contract rather than hidden internally.

## Dependencies
Named type and module references tie this signature to adjacent standard-library contracts such as `Lexing`, `Obj`.

## Integration Points
This interface integrates at the compatibility boundary: other `stdcompat` modules can re-expose or adapt it while downstream OCaml code type-checks against a version-pinned standard-library shape. Cross-module integration is visible in direct references to `Lexing`, `Obj`, which define the surrounding runtime, parsing, formatting, or collection contracts.

## Risks
The main maintenance risk is interface drift: any mismatch between this signature and the implementation or the intended upstream OCaml version will break compatibility in ways that surface at compile time or, for unsafe primitives, at runtime. Callers must also handle the declared exception paths, since error cases are part of the advertised control surface. Mutable state APIs imply aliasing and lifecycle hazards, especially when a compatibility layer preserves names but implementations differ subtly across OCaml releases.

## Test/Build Signals
The strongest build signal is whether code against this `.mli` compiles cleanly with the matching implementation and expected OCaml toolchain version. Behavioral tests should cover representative success and failure flows, since these APIs often coordinate with parsers, formatters, scanners, or generated tables whose mistakes are not obvious from the types alone. Within this research slice, there are no inline test hints or build directives in the interface, so validation signals have to be inferred from the exported surface.
