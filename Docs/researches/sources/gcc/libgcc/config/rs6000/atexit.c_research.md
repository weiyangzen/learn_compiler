# Research: sources/gcc/libgcc/config/rs6000/atexit.c

## Purpose
Implements `atexit` on rs6000 by delegating to `__cxa_atexit` with the current module's DSO handle when available.

## Important APIs/data structures
- Exports `atexit`.
- References weak `__dso_handle`.
- Uses declarations from `exit.h`.

## Control flow
- Casts the zero-argument callback to the `__cxa_atexit` callback shape and passes either the module handle or `NULL`.

## Dependencies
- Includes `<stdlib.h>` and `exit.h`.
- Depends on `__cxa_atexit` implementation in the same subsystem.

## Integration points
- Bridges plain C `atexit` registration into the shared exit-function list infrastructure used by C++ destructors as well.

## Risks
- Correct teardown behavior depends on the weak `__dso_handle` convention matching the surrounding CRT objects.

## Test/build signals
- Runtime validation should confirm `atexit` handlers fire in program exit and shared-library unload scenarios where applicable.

