# Research: sources/gcc/gcc/m2/mc-boot/GSysStorage.h

## Purpose
This header defines the public storage-management ABI for the GNU Modula-2 runtime. It exposes allocation primitives that runtime modules can use without calling libc directly.

## Important APIs/Data Structures
The interface consists of `SysStorage_ALLOCATE`, `SysStorage_DEALLOCATE`, `SysStorage_REALLOCATE`, `SysStorage_Available`, and `SysStorage_Init`. The design uses `void **` rather than returning pointers directly, which lets implementations update caller-owned slots and null them on deallocation.

## Control Flow
There is no executable logic in the header. From a caller perspective, the intended flow is initialize if needed, allocate into a pointer slot, optionally reallocate the same slot, test capacity with `Available`, and deallocate through the same by-reference slot.

## Dependencies
The declarations depend on `GSYSTEM.h` plus standard generated header scaffolding from `config.h`, `system.h`, and `<stdbool.h>`. No container or helper types are declared beyond the shared `PROC` boilerplate.

## Integration Points
This file is the declaration side of `GSysStorage.cc` and provides a stable C ABI for other generated runtime units. Because the functions are wrapped in `extern "C"`, both C and C++ code in the GCC runtime can include it without symbol mangling issues.

## Risks
The header does not document failure behavior, ownership rules, or required size accuracy on deallocation, so misuse is easy without implementation knowledge. The by-reference pointer API is also unconventional compared with standard `malloc` wrappers and can lead to aliasing mistakes if multiple variables reference the same allocation.

## Test/Build Signals
The banner shows the file is generated from `SysStorage.def`, so the real source of truth is upstream in the Modula-2 definition. The narrow declaration-only structure and conventional include guard indicate this header is meant to be widely included in runtime builds with no side effects.
