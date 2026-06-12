# Research: sources/gcc/libcc1/compiler-name.hh

## Purpose
Defines canonical driver base names used by libcc1 when searching for C and C++ compilers.

## Important APIs and Data Structures
- `C_COMPILER_NAME` is `"gcc"`.
- `CP_COMPILER_NAME` is `"g++"`.

## Control Flow
This header contains no runtime logic; it is a small compile-time constants file guarded by an include guard.

## Dependencies
No external dependencies beyond normal C/C++ preprocessing.

## Integration Points
The compiler-discovery layer can combine these names with target-triplet regex logic from `compiler.cc` and adjacent code to locate suitable compiler executables.

## Risks
Hard-coded driver names assume GCC-style tool naming. Alternate toolchain layouts or renamed drivers must be handled by higher-level override paths rather than this header.

## Test/Build Signals
Build success ensures consumers can include the header. Runtime correctness depends on compiler-discovery tests elsewhere in libcc1 rather than on this file directly.
