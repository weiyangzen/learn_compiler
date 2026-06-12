# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.01/nativeint.mli

## Purpose
This file defines the public signature for the `nativeint` interface snapshot for OCaml 4.01 exposed by `stdcompat`'s versioned interface bundle. Because it is an `.mli`, its main role is to freeze the callable surface and type shape that compatibility layers and downstream code can rely on without seeing implementation details. In this snapshot, `nativeint` is primarily described through 12 value declarations, 1 type declarations, 20 external bindings.

## Important APIs/Data Structures
The signature exposes 1 type-level declarations, including `t`. The operational surface is centered on value bindings like `zero`, `one`, `minus_one`, `succ`, `pred`, `abs`, `size`, `max_int`. The interface also publishes 20 runtime-backed external entry points, notably `neg`, `add`, `sub`, `mul`, `div`, `rem`.

## Control Flow
There is no executable control flow in the interface itself; the visible flow is the sequence of public operations and the type constraints they impose on callers and implementers. Mutation-oriented entry points indicate a lifecycle that starts with construction or initialization, proceeds through updates, and ends with queries, resets, or serialization-style extraction.

## Dependencies
The file mostly depends on built-in OCaml types and syntax, so its coupling is implicit rather than expressed through many qualified module references. External declarations also couple the signature to OCaml runtime primitives or C stubs, which means implementation compatibility depends on matching low-level symbols and memory conventions.

## Integration Points
This interface integrates at the compatibility boundary: other `stdcompat` modules can re-expose or adapt it while downstream OCaml code type-checks against a version-pinned standard-library shape.

## Risks
The main maintenance risk is interface drift: any mismatch between this signature and the implementation or the intended upstream OCaml version will break compatibility in ways that surface at compile time or, for unsafe primitives, at runtime. Unsafe/runtime-facing operations raise additional risk around memory representation, bounds assumptions, marshaling layout, and ABI alignment. Mutable state APIs imply aliasing and lifecycle hazards, especially when a compatibility layer preserves names but implementations differ subtly across OCaml releases.

## Test/Build Signals
The strongest build signal is whether code against this `.mli` compiles cleanly with the matching implementation and expected OCaml toolchain version. For runtime-backed externals, linking and smoke tests are important because signature correctness alone does not prove stub availability or semantic safety. Behavioral tests should cover representative success and failure flows, since these APIs often coordinate with parsers, formatters, scanners, or generated tables whose mistakes are not obvious from the types alone. Within this research slice, there are no inline test hints or build directives in the interface, so validation signals have to be inferred from the exported surface.
