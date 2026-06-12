# Research: sources/ccache/src/ccache/util/cpu.hpp

## Purpose
Declares CPU feature probing helpers.

## Important APIs/data structures
Currently exposes a single function: `bool cpu_supports_avx2();`.

## Control flow
The header is a thin declaration layer over runtime feature detection implemented elsewhere.

## Dependencies
No heavy dependencies beyond the namespace declaration.

## Integration points
Callers can use this header to gate optional vectorized code paths.

## Risks
The interface is intentionally narrow, so adding more feature probes later will require extending this API and its tests.

## Test/build signals
Its existence indicates the project cares about runtime hardware dispatch rather than compile-time-only tuning.
