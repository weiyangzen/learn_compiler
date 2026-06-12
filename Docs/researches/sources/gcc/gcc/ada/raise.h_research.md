# Research: sources/gcc/gcc/ada/raise.h

## Purpose
`raise.h` defines the shared C interface for GNAT exception/runtime support. It is the narrow contract used by runtime C files that participate in initialization, exception raising, signal/SEH handling, and shutdown.

## Important APIs/data structures
- `struct Exception_Data` is the C mirror of `System.Standard_Library` exception metadata, carrying language tag, name pointer, foreign data, and a raise hook.
- `Exception_Id` is the canonical pointer type for exception identifiers.
- Forward declaration of `struct Exception_Occurrence`.
- Declarations for allocator hooks, runtime init/finalize hooks, handler installation, SEH installation, context adjustment, and `gnat_exit_status`.

## Control flow
The header itself has no control flow. It exists to give multiple C units a consistent view of exception metadata and exported runtime entry points.

## Dependencies
- Uses compiler-provided builtin integer types like `__UINTPTR_TYPE__` and `__SIZE_TYPE__`.
- Must remain aligned with Ada runtime declarations that define the real exception objects and hooks.

## Integration points
- Included by `raise.c`, `raise-gcc.c`, `rtinit.c`, and `seh_init.c`.
- Serves as the bridge between Ada exception metadata and C unwinder/OS integration code.

## Risks
- Field layout of `Exception_Data` is ABI-critical; drift breaks exception matching and foreign-data interpretation.
- The file exposes many cross-unit hooks, so declaration mismatch becomes a link-time or runtime failure rather than a local compile issue.

## Test/build signals
- Primary signal is consistent compilation and linking across all runtime units that consume exception metadata.
- Runtime signals come indirectly from successful exception propagation, handler installation, and initialization/finalization sequences.
