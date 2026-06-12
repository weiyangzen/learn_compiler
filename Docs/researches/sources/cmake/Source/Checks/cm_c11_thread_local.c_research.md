# Research: sources/cmake/Source/Checks/cm_c11_thread_local.c

## Purpose
Provides the smallest possible translation unit for checking whether the compiler accepts C11 `_Thread_local` syntax.

## Important APIs/Data Structures
- The probe is just a file-scope `_Thread_local int i = 42;` plus a trivial `main`.

## Control Flow
- If the compiler accepts the storage specifier under `-DCMAKE_C_STANDARD=11`, the probe compiles; otherwise the surrounding CMake script marks the feature broken.

## Dependencies
- Depends only on the compiler’s C11 frontend behavior.

## Integration Points
- Consumed by `cm_c11_thread_local.cmake` through `try_compile`.

## Risks
- The source is intentionally tiny, so it catches syntax acceptance but not broader TLS runtime issues.

## Test/Build Signals
- Signal is compile success or failure under the probe script.
