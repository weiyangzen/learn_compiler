# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/marshal.mli

## Purpose
This interface defines serialization and deserialization of OCaml values for the OCaml 4.12 compatibility surface shipped under `stdcompat-current`. This is a runtime-facing surface, so it exposes environment and system hooks that can affect process-wide behavior.

## Important APIs/Data Structures
- Types/data carriers: `extern_flags`.
- Representative entry points: `from_string`, `from_channel`, `to_channel`, `to_buffer`, `from_bytes`, `header_size`, `data_size`, `total_size`, `to_bytes`, `to_string`.

## Control Flow
No hidden scheduler or protocol is visible from the signature. Call flow is synchronous and caller-directed around the exported values, with any notable branching encoded either in sum types, option/result return values, or explicitly declared exceptions.

## Dependencies
Direct signature references mention `No_sharing`, `Closures`, `Compat_32`.

## Integration Points
Its primary integration role is as a version-pinned OCaml 4.12 signature inside `stdcompat`, so downstream code can compile against the expected stdlib surface even when compiler versions differ. Callers integrate it close to runtime boundaries, so misuse can affect global process behavior, memory semantics, serialization formats, or exception visibility outside a local module.

## Risks
The surface includes runtime-sensitive or potentially unsafe capabilities, so incorrect use can lead to non-portable behavior, GC surprises, broken invariants, or hard-to-debug crashes. Because only the interface is in scope here, any complexity hidden in the implementation, performance characteristics, or undocumented invariants must be validated elsewhere before depending on subtle behavior.

## Test/Build Signals
The strongest local build signal is signature compatibility: `sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.12/marshal.mli` is an `.mli` contract under a versioned `interfaces/` tree, and this file alone exposes 1 type(s), 10 value/external declaration(s). Useful validation in this subset would be compile-time checks against callers/functor instantiations plus focused behavior tests for any exported mutation, callbacks, formatting/scanning protocol, or exception paths. No `.ml` implementation, test file, or build rule was part of the allowed input, so runtime semantics and performance must be confirmed outside this research pass.
