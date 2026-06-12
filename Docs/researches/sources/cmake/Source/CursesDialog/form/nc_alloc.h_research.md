# Research: sources/cmake/Source/CursesDialog/form/nc_alloc.h

## Purpose
`nc_alloc.h` is the memory-allocation policy header used by ncurses internals. It abstracts optional debug allocators, optional leak-cleanup support, and typed allocation helpers.

## Important APIs/Data Structures
- Feature-controlled allocator integration:
  - `HAVE_LIBDMALLOC`
  - `HAVE_LIBDBMALLOC`
  - `NO_LEAKS`
  - `HAVE_NC_FREEALL`
- Exit indirection:
  - `ExitProgram(code)` maps either to `_nc_free_and_exit(code)` or `return code`
- Allocation helpers:
  - `_nc_doalloc`
  - optional `_nc_strdup`
  - `typeMalloc`, `typeCalloc`, `typeRealloc`

## Control Flow
- Preprocessor logic selects whether to include `dmalloc.h` or `dbmalloc.h`; if unavailable, the macros are forced back to `0`.
- If any debug/leak mode is enabled, the header declares cleanup routines and redirects `ExitProgram` to the cleanup-aware exit path.
- Otherwise, `ExitProgram(code)` is a plain `return code`.
- Typed macros expand directly to `malloc`, `calloc`, or `_nc_doalloc`.

## Dependencies
- Depends on configuration macros such as `HAVE_LIBDMALLOC`, `HAVE_LIBDBMALLOC`, `HAVE_STRDUP`, and `GCC_NORETURN`.
- Uses `<dmalloc.h>` / `<dbmalloc.h>` conditionally and standard allocation functions.

## Integration Points
- `mf_common.h` includes this header, so its allocation helpers are available across the form/menu internals.
- Any module using `typeRealloc` relies on `_nc_doalloc` rather than raw `realloc`, centralizing allocation policy.

## Risks
- Behavior shifts materially by build configuration; cleanup paths and allocator semantics differ between debug and normal builds.
- `ExitProgram(code)` as a macro that sometimes returns and sometimes terminates can complicate control-flow reasoning in callers.

## Test/Build Signals
- Build signals are primarily configuration-driven: successful compilation with and without external debug allocators, and correct symbol availability for `_nc_free_and_exit`, `_nc_doalloc`, and `_nc_strdup`.
- Runtime checks should verify leak-cleanup builds do not bypass cleanup on program termination.
