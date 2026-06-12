# Research: sources/gcc/gcc/m2/gm2-libs/cxxabi.def

## Purpose
Defines a Modula-2 foreign interface to core C++ exception ABI entry points so the compiler/runtime can interoperate with C++ catch/rethrow machinery.

## Important APIs/Data Structures
The module imports `SYSTEM.ADDRESS` and exports `__cxa_begin_catch`, `__cxa_end_catch`, and `__cxa_rethrow`. There are no local records or enums; the interface is intentionally thin and ABI-oriented.

## Control Flow
There is no executable control flow in the definition module. Consumers import the declarations and call directly into the linked C++ ABI implementation.

## Dependencies
Depends on the Modula-2 `SYSTEM` module for raw addresses and on a compatible C++ ABI library exporting the `__cxa_*` symbols.

## Integration Points
Used by compiler-generated or runtime support code that needs to enter and leave C++ catch contexts while preserving the platform ABI used by GCC/g++.

## Risks
These symbols are implementation-specific rather than portable language-level APIs. Any mismatch between the runtime library actually linked and the g++ ABI expected by this definition will fail at link time or during exception unwinding.

## Test/Build Signals
Successful build requires the imported symbols to resolve against the C++ ABI library. There are no tests in this file; validation is by compiling/linking code that exercises Modula-2 and C++ exception interop.
