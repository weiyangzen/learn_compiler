# Research: sources/gcc/include/sort.h

## Purpose
This header exposes a single sorting helper for arrays of pointers. It is a thin declaration file rather than a policy-heavy abstraction.

## Important APIs/Data Structures
The only public API is `sort_pointers(size_t, void **, void **)`. The signature implies a count plus two pointer-array parameters, but the header does not document their exact semantic roles; that behavior is left to the implementation.

## Control Flow
No control flow appears in the header. Consumers call `sort_pointers` with prebuilt pointer arrays and depend on the implementation to reorder or permute them.

## Dependencies
The header pulls in `<sys/types.h>`, conditionally `<stddef.h>`, and `ansidecl.h`. It exports no structs or macros beyond the include guard.

## Integration Points
This is a utility declaration for GCC components that need consistent pointer sorting without exposing the algorithm in each caller. The sparse surface area suggests it is intended as a shared helper rather than a customizable container.

## Risks
Because the contract is underdocumented here, callers must know the implementation-specific meaning of the second and third parameters. That makes the header alone insufficient for safe reuse outside code already aligned with the corresponding `.c` file.

## Test/Build Signals
The minimal API means most verification must come from implementation-level tests. From the header alone, the main signal is ABI stability around `size_t` and `void **` usage across C and C++ consumers.
