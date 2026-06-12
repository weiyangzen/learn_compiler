# Research: sources/gcc/gcc/testsuite/gcc.target/arm/addr-modes.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/addr-modes.h` is a shared helper header used by neighboring tests to centralize addr modes constants, macros, or declarations.

## Important APIs/Data Structures
- Preprocessor macros: `PRE_STORE, POST_STORE, POST_STORE_VEC, PRE_LOAD, POST_LOAD, POST_LOAD_VEC`.

## Control Flow
This header contributes control flow indirectly. Its macros and declarations are expanded inside companion source files, so the interesting sequencing happens when those tests instantiate the helpers and let the compiler fold, lower, or validate the generated code.

## Dependencies
The file depends primarily on GCC's target-specific testsuite driver and the backend being built with support for the architecture named in its path.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating.

## Risks
The main risk is silent drift between the source intent and the backend behavior if the embedded expectations are too narrow.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
