# Research: sources/gcc/libgcc/config/rs6000/crtcxa.c

## Purpose
Initializes the AIX `__dso_handle` value and installs a destructor that triggers `__cxa_finalize` for the current module.

## Important APIs/data structures
- Defines `__dso_handle` as self-referential in shared builds or `0` in static builds.
- Exports `__init_aix_libgcc_cxa_atexit` with `destructor(65535)` priority.

## Control flow
- On module teardown, `__init_aix_libgcc_cxa_atexit` calls `__cxa_finalize(__dso_handle)` so only handlers for this DSO are run.

## Dependencies
- Depends on `__cxa_finalize`.
- Uses AIX destructor ordering semantics.

## Integration points
- Connects libgcc's exit-function registry to AIX DSO finalization semantics.

## Risks
- Correctness depends on destructor ordering and on the chosen `__dso_handle` identity remaining stable across the module lifetime.

## Test/build signals
- Best validated with AIX shared-library unload tests and static/shared combinations that register `__cxa_atexit` handlers.

