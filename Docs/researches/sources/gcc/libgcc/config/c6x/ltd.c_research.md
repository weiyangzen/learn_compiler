# Research: sources/gcc/libgcc/config/c6x/ltd.c

## Purpose
This file implements a single soft-fp comparison helper for `sources/gcc/libgcc/config/c6x/ltd.c`. It unpacks the input format, performs the target's ABI-mandated comparison through soft-fp macros, raises any required exceptions, and returns a booleanized comparison result.

## Important APIs/Data Structures
The file is intentionally small; its main surface area is the single exported symbol or section fragment defined in the body.

## Control Flow
The file is organized as a set of small helper entry points or compile-time declarations rather than a large shared algorithm. Control flow is therefore mostly straight-line within each routine, with dispatch happening through preprocessor selection or direct calls from compiler-generated code.

## Dependencies
Direct includes: #include <soft-fp/soft-fp.h>, #include <soft-fp/double.h>. Uses GCC soft-fp machinery (`FP_UNPACK_*`, `FP_CMP_*`, exception macros) for format-accurate floating-point behavior.

## Integration Points
Its main integration point is the target libgcc archive/shared library, where the backend, linker, or startup sequence expects the named symbol or section fragment to exist.

## Risks
Floating-point corner cases matter here; NaN selection, exception behavior, endian assumptions, and tininess policy must match the target ABI exactly.

## Test/Build Signals
Primary validation signal is soft-fp/libgcc floating-point test coverage, especially compare, NaN, endian, and conversion edge cases.
