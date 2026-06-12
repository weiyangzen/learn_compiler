# Research: sources/gcc/gcc/go/go-gcc.h

## Purpose
This header publishes the factory functions that expose GCC-backed implementations of the abstract Go frontend services `Backend` and `Linemap`.

## Important APIs/Data Structures
- Forward declaration `class Backend`.
- `Backend *go_get_backend();`
- `Linemap *go_get_linemap();`

## Control Flow
The header itself has no logic. At runtime, `go-lang.cc` calls these factories during `go_langhook_init`, then passes the resulting objects into `go_create_gogo`.

## Dependencies
It assumes `Backend` and `Linemap` are known abstract interfaces in the frontend. `Linemap` is referenced without a local forward declaration here, so includers must already have visibility from prior headers or transitive includes.

## Integration Points
This is the main discovery point for GCC-specific service implementations. `go-linemap.cc` and `go-gcc.cc` provide the corresponding definitions.

## Risks
The header is tiny, but it is part of an initialization-critical boundary. Missing declarations, changed return types, or include-order assumptions around `Linemap` would break frontend startup.

## Test/Build Signals
Compile and link integration provide the primary signal. Frontend initialization tests indirectly verify both factories exist and return usable objects.
