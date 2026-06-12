# Research: sources/coccinelle/bundles/parmap/parmap/src/setcore.ml

## Purpose
Exposes OCaml bindings for CPU-core discovery and affinity pinning used by Parmap workers.

## Important APIs/Data Structures
- `external numcores : unit -> int = "numcores"`.
- `external setcore : int -> unit = "setcore"`.

## Control Flow
There is no OCaml logic beyond binding names to native C stub implementations.

## Dependencies
Depends entirely on `setcore_stubs.c` and the generated `setcore_stubs.h` feature macros.

## Integration Points
Parmap can use these bindings to decide worker counts and pin worker processes to specific CPUs for performance.

## Risks
All behavior is delegated to native code, so portability and failure behavior depend on the underlying stub implementation and OS support.

## Test/Build Signals
The main signal is successful stub linkage and runtime operation when pinning is enabled. Failures would surface as missing primitive errors or affinity-related runtime messages.
