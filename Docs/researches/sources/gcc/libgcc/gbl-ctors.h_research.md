# Research: sources/gcc/libgcc/gbl-ctors.h

## Purpose
`gbl-ctors.h` defines the shared declarations and constructor-walking macro used by old-style global constructor/destructor startup code. It keeps `libgcc2.c` and `crtstuff.c` aligned when both need the same ctor-processing logic.

## Important APIs/data structures
- `typedef void (*func_ptr)(void);`
- Extern ctor/dtor list markers: `__CTOR_LIST__` and `__DTOR_LIST__`.
- Extern startup/shutdown routines: `__do_global_ctors` and `__do_global_dtors`.
- Macro `DO_GLOBAL_CTORS_BODY` encapsulates the list-walking algorithm.

## Control flow
- `DO_GLOBAL_CTORS_BODY` reads the first word of `__CTOR_LIST__` as either an element count or the `-1` sentinel.
- If the sentinel form is used, it counts forward until the null terminator.
- It then invokes constructors in reverse order from the last entry down to index 1.

## Dependencies
- Assumes GCC-style ctor/dtor table conventions and that the list is null-terminated.
- Can be overridden by defining `DO_GLOBAL_CTORS_BODY` before inclusion for targets with custom strategies.

## Integration points
- Included by `crtstuff.c` and historically by `libgcc2.c` to avoid duplicated ctor-walking logic.
- Supports systems using legacy `.ctors` arrays rather than modern `.init_array`.

## Risks
- The macro assumes one of two specific table formats; if the linker or target emits a different layout, constructor dispatch breaks badly.
- Being macro-based, any override must remain exactly compatible with the calling context in every includer.

## Test/build signals
- There is no standalone build product; correctness is visible through working static object construction order.
- Regression tests should include both counted and sentinel-based ctor-list layouts if a target supports them.
- Breakage usually surfaces as missing or misordered C++ static initialization.
