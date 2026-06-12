# Research: sources/gcc/gcc/omp-api.h

## Purpose
This header declares helper functions for recognizing OpenMP runtime API procedure names and calls. It exists as a small shared interface, including for the Fortran front end.

## Important APIs/Data Structures
- `bool omp_runtime_api_procname (const char *name)`: checks whether a function name is reserved by the OpenMP runtime API.
- `bool omp_runtime_api_call (const_tree fndecl)`: checks whether a call target corresponds to an OpenMP runtime API function.
- `char omp_get_fr_id_from_name (const char *)`: maps an OpenMP name to an internal Fortran-facing identifier.
- `const char *omp_get_name_from_fr_id (int)`: reverse mapping from internal identifier to API name.

## Control Flow
This file only declares the API. Callers use the predicate helpers during semantic checking to reject or special-case reserved OpenMP names and calls. The mapping helpers provide a compact translation layer for front ends, especially Fortran, to move between textual names and internal IDs.

## Dependencies
- Includes `coretypes.h` for `const_tree`.
- Implementations live in `omp-general.cc`, as noted by the comment.

## Integration Points
- Used by GCC front ends that need OpenMP reserved-name checks.
- Explicitly separated for convenient inclusion by the Fortran front end without dragging in larger OpenMP implementation headers.

## Risks
- Very small API surface, but name/ID mapping must stay synchronized with the actual OpenMP runtime builtin tables.
- Any divergence between `omp_runtime_api_procname` and builtin/runtime registration could cause false diagnostics or missed diagnostics.

## Test/Build Signals
- Header-only declarations; compile signal is simply that dependent front ends can include it cleanly.
- Behavioral signals would come from OpenMP semantic tests that validate reserved procedure-name diagnostics and Fortran/OpenMP name translation.
