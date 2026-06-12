# Research: sources/coccinelle/bundles/parmap/parmap/config/discover.ml

## Purpose
Uses Dune Configurator to generate platform-specific compatibility artifacts for Parmap at build time.

## Important APIs/Data Structures
- Embedded probe programs `sched_setaffinity_code` and `thread_policy_set_code`.
- Chooses `map_file` implementation for `parmap_compat.ml` based on the OCaml version.
- Generates `setcore_stubs.h` with feature macros.

## Control Flow
`C.main` reads the OCaml version, writes a one-line compatibility module selecting `Bigarray.Genarray.map_file` or `Unix.map_file`, then runs C feature tests and emits header defines reflecting affinity support.

## Dependencies
Depends on `Configurator.V1`, the C toolchain Dune exposes, and the local OCaml compiler configuration.

## Integration Points
This file replaces the older autoconf path in Dune builds. Its outputs are consumed by Parmap's compatibility layer and `setcore_stubs.c`.

## Risks
The version match is explicit for several pre-4.06 compilers, so unusual compiler versions could fall into an unintended branch. Probe failures directly alter generated API selections and C preprocessor macros.

## Test/Build Signals
Successful Dune configuration is the immediate signal. Later compilation of generated `parmap_compat.ml` and `setcore_stubs.c` validates the emitted files.
