# Research: sources/gcc/gcc/d/d-frontend.h

## Purpose
This header exposes the D runtime memory-management entry points needed by the GCC D frontend and provides a typed helper for GC-backed placement construction. It is a narrow integration seam between frontend C++ code and the runtime.

## Important APIs/data structures
- Runtime declarations: `rt_init`, `rt_term`, `gc_disable`, `gc_malloc`, `gc_free`, `gc_collect`.
- Template helper `d_gc_malloc<T>()`: allocates `sizeof(T)` from the runtime GC and placement-news a default-constructed `T`.

## Control flow
There is no runtime logic in the header itself. Frontend code includes this header to call runtime initialization/termination or to allocate frontend-owned GC objects consistently. `d_gc_malloc<T>()` wraps `gc_malloc()` and immediately constructs the object in-place.

## Dependencies
- Depends on the D runtime exporting the declared C symbols with compatible signatures.
- Used throughout D frontend sources that need GC-managed allocations.

## Integration points
- `d-lang.cc` uses `rt_init()` and `gc_disable()` during frontend initialization.
- Multiple source files use `d_gc_malloc<T>()` to allocate DMD containers and synthetic AST nodes.

## Risks
- The helper assumes `gc_malloc()` returns suitably aligned memory for any `T`.
- Runtime/ABI mismatches would break allocation or startup early and broadly.

## Test/build signals
- Frontend startup and any code paths allocating DMD-side containers through `d_gc_malloc<T>()` implicitly test this header.
- Link failures against runtime allocation symbols are the clearest build signal.
