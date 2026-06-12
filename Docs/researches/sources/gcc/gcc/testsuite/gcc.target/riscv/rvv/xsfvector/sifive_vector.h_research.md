# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xsfvector/sifive_vector.h

## Purpose
This file is a lightweight testsuite wrapper that forces GCC tests to use `stdint-gcc.h` before including the standard RVV header used for SiFive extension tests. It exists to avoid pulling `stdint.h` from the host C library, which would otherwise make multilib-disabled cross tests less stable, especially for RV32 configurations.

## Important APIs/Data Structures
The file defines only preprocessor guard macros and include redirection. Important elements are #ifndef _SIFIVE_VECTOR_WRAP_H, #define _GCC_WRAP_STDINT_H, #define _SIFIVE_VECTOR_WRAP_H plus the wrapper includes #include "stdint-gcc.h", #include_next <riscv_vector.h>; there are no functions, typedefs, or runtime data structures.

## Control Flow
There is no runtime control flow. Preprocessor flow is the entire behavior: set `_GCC_WRAP_STDINT_H`, include `stdint-gcc.h`, then forward to the next header in the include search path via `#include_next`.

## Dependencies
Dependencies are entirely compile-time: `sifive_vector.h` depends on `stdint-gcc.h` and the downstream vendor header selected by `#include_next`. The include guard prevents duplicate wrapper expansion in a single translation unit.

## Integration Points
Other tests in the same directory include this wrapper instead of the system vendor header. That means the file participates in every intrinsic declaration used by the associated extension tests, but only as an include-path shim.

## Risks
The main risk is silent include-path drift: if the wrapped header name or search order changes, tests can start using the wrong declarations or host headers. Guard macro mismatches would also be hard to notice because failures appear later in unrelated vector tests.

## Test/Build Signals
The file has no `dg-final` assertions of its own. Its build signal is indirect: successful compilation of dependent tests confirms that the wrapper kept host `stdint` out of the include chain and still exposed the expected intrinsic prototypes.

