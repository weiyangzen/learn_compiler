# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.03/scanf.mli

## Purpose
This file defines the public signature for the `scanf` interface snapshot for OCaml 4.03 exposed by `stdcompat`'s versioned interface bundle. Because it is an `.mli`, its main role is to freeze the callable surface and type shape that compatibility layers and downstream code can rely on without seeing implementation details. In this snapshot, `scanf` is primarily described through 24 value declarations, 4 type declarations, 1 module/functor declarations.

## Important APIs/Data Structures
The signature exposes 4 type-level declarations, including `in_channel`, `scanbuf`, `file_name`, `('a,`. Module layering is part of the public contract through 1 module or functor declarations such as `module Scanning :`. The operational surface is centered on value bindings like `stdin`, `open_in`, `open_in_bin`, `close_in`, `from_file`, `from_file_bin`, `from_string`, `from_function`. Exception signaling is part of the API via `Scan_failure`.

## Control Flow
There is no executable control flow in the interface itself; the visible flow is the sequence of public operations and the type constraints they impose on callers and implementers. Module types and functors define construction-time flow: consumers first satisfy required argument signatures, then obtain a concrete module whose operations follow the declared ordering and invariants. Exception declarations show that failure and parser/runtime exits are surfaced through the module contract rather than hidden internally.

## Dependencies
Named type and module references tie this signature to adjacent standard-library contracts such as `Scanning`, `Scanf`.

## Integration Points
This interface integrates at the compatibility boundary: other `stdcompat` modules can re-expose or adapt it while downstream OCaml code type-checks against a version-pinned standard-library shape. Functor and module-type exports make it an extension point for user-defined ordered, hashed, or formatter-aware components that must plug into the same signature.

## Risks
The main maintenance risk is interface drift: any mismatch between this signature and the implementation or the intended upstream OCaml version will break compatibility in ways that surface at compile time or, for unsafe primitives, at runtime. Callers must also handle the declared exception paths, since error cases are part of the advertised control surface.

## Test/Build Signals
The strongest build signal is whether code against this `.mli` compiles cleanly with the matching implementation and expected OCaml toolchain version. Functorized signatures benefit from instantiation tests that exercise minimal conforming modules and verify the exposed result types and operations line up. Behavioral tests should cover representative success and failure flows, since these APIs often coordinate with parsers, formatters, scanners, or generated tables whose mistakes are not obvious from the types alone. Within this research slice, there are no inline test hints or build directives in the interface, so validation signals have to be inferred from the exported surface.
