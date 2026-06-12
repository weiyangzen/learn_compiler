# Research: sources/gcc/gcc/config/host-darwin.h

## Purpose
This header declares the Darwin-specific PCH mapping helpers and binds them into GCC’s host hook table. It is the narrow interface layer between the generic host-hook system and the Darwin implementation.

## Important APIs/data structures
The key APIs are `darwin_gt_pch_get_address(size_t, int)` and `darwin_gt_pch_use_address(void *&, size_t, int, size_t)`. The critical integration macros are `HOST_HOOKS_GT_PCH_GET_ADDRESS` and `HOST_HOOKS_GT_PCH_USE_ADDRESS`.

## Control flow
There is no runtime logic in the header itself. Control is established by macro redirection: once this header is included, generic host-hook initialization resolves PCH address selection and mapping through the Darwin functions.

## Dependencies
It depends on the function definitions in `host-darwin.cc` and on GCC’s host-hook framework recognizing the `HOST_HOOKS_GT_PCH_*` macro names.

## Integration points
Its only integration point is the host hook layer used during PCH read/write operations on Darwin hosts. The header ensures Darwin behavior is selected without modifying generic PCH code.

## Risks
The risk surface is low but important: stale prototypes or hook-macro mismatches would compile-fail or silently disable the intended Darwin behavior. Because the implementation uses reference arguments, C/C++ signature mismatches would be particularly disruptive.

## Test/build signals
Build success requires the declarations to match `host-darwin.cc`. Practical signals are successful linkage of Darwin host tools and correct selection of Darwin PCH hooks during bootstrap or PCH test runs.
