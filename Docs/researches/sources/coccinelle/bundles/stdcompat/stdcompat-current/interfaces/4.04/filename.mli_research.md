# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.04/filename.mli

## Purpose
This file defines the public signature for the `filename` interface snapshot for OCaml 4.04 exposed by `stdcompat`'s versioned interface bundle. Because it is an `.mli`, its main role is to freeze the callable surface and type shape that compatibility layers and downstream code can rely on without seeing implementation details. In this snapshot, `filename` is primarily described through 19 value declarations.

## Important APIs/Data Structures
The operational surface is centered on value bindings like `current_dir_name`, `parent_dir_name`, `dir_sep`, `concat`, `is_relative`, `is_implicit`, `check_suffix`, `chop_suffix`.

## Control Flow
There is no executable control flow in the interface itself; the visible flow is the sequence of public operations and the type constraints they impose on callers and implementers. Mutation-oriented entry points indicate a lifecycle that starts with construction or initialization, proceeds through updates, and ends with queries, resets, or serialization-style extraction.

## Dependencies
Named type and module references tie this signature to adjacent standard-library contracts such as `Filename`.

## Integration Points
This interface integrates at the compatibility boundary: other `stdcompat` modules can re-expose or adapt it while downstream OCaml code type-checks against a version-pinned standard-library shape.

## Risks
The main maintenance risk is interface drift: any mismatch between this signature and the implementation or the intended upstream OCaml version will break compatibility in ways that surface at compile time or, for unsafe primitives, at runtime. Mutable state APIs imply aliasing and lifecycle hazards, especially when a compatibility layer preserves names but implementations differ subtly across OCaml releases.

## Test/Build Signals
The strongest build signal is whether code against this `.mli` compiles cleanly with the matching implementation and expected OCaml toolchain version. Within this research slice, there are no inline test hints or build directives in the interface, so validation signals have to be inferred from the exported surface.
