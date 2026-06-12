# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.03/lexing.mli

## Purpose
This file defines the public signature for the `lexing` interface snapshot for OCaml 4.03 exposed by `stdcompat`'s versioned interface bundle. Because it is an `.mli`, its main role is to freeze the callable surface and type shape that compatibility layers and downstream code can rely on without seeing implementation details. In this snapshot, `lexing` is primarily described through 18 value declarations, 3 type declarations.

## Important APIs/Data Structures
The signature exposes 3 type-level declarations, including `position`, `lexbuf`, `lex_tables`. The operational surface is centered on value bindings like `dummy_pos`, `from_channel`, `from_string`, `from_function`, `lexeme`, `lexeme_char`, `lexeme_start`, `lexeme_end`.

## Control Flow
There is no executable control flow in the interface itself; the visible flow is the sequence of public operations and the type constraints they impose on callers and implementers.

## Dependencies
The file mostly depends on built-in OCaml types and syntax, so its coupling is implicit rather than expressed through many qualified module references.

## Integration Points
This interface integrates at the compatibility boundary: other `stdcompat` modules can re-expose or adapt it while downstream OCaml code type-checks against a version-pinned standard-library shape.

## Risks
The main maintenance risk is interface drift: any mismatch between this signature and the implementation or the intended upstream OCaml version will break compatibility in ways that surface at compile time or, for unsafe primitives, at runtime. Mutable state APIs imply aliasing and lifecycle hazards, especially when a compatibility layer preserves names but implementations differ subtly across OCaml releases.

## Test/Build Signals
The strongest build signal is whether code against this `.mli` compiles cleanly with the matching implementation and expected OCaml toolchain version. Behavioral tests should cover representative success and failure flows, since these APIs often coordinate with parsers, formatters, scanners, or generated tables whose mistakes are not obvious from the types alone. Within this research slice, there are no inline test hints or build directives in the interface, so validation signals have to be inferred from the exported surface.
