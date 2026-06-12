# Research: sources/gcc/gcc/config/sol2-stubs.cc

## Purpose
This file provides a stub implementation of the Solaris C++ mangling-context hook for non-C++ front ends.

## Important APIs/Data Structures
- Single function `solaris_cxx_decl_mangling_context`.
- Uses GCC tree types but intentionally returns `NULL_TREE` unconditionally.

## Control Flow
There is no branching beyond the trivial return. Non-C++ builds link this file so targets can reference the hook symbol without pulling in C++ front-end code.

## Dependencies
It depends only on generic GCC headers and the symbol contract declared in `sol2-protos.h`. The actual C++ behavior lives in `sol2-cxx.cc`.

## Integration Points
This file satisfies the same external hook name that `sol2.h` advertises, allowing non-C++ front ends to share the Solaris target definition without per-language conditional target initializers.

## Risks
The main risk is accidental linkage of the stub in a C++-enabled configuration, which would silently disable the intended ABI workaround. Otherwise it is intentionally minimal.

## Test/Build Signals
Build systems that compile Solaris support for multiple languages rely on this symbol to link successfully. The expected runtime signal is simply that non-C++ front ends do not need or exercise C++ mangling special cases.
