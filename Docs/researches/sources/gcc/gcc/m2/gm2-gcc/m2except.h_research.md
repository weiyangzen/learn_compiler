# Research: sources/gcc/gcc/m2/gm2-gcc/m2except.h

## Purpose
`m2except.h` is the C/C++ declaration surface for gm2 exception-tree construction. It exposes the small public API implemented in `m2except.cc`.

## Important APIs/data structures
- Initialization: `m2except_InitExceptions`.
- Tree builders:
  - `m2except_BuildThrow`
  - `m2except_BuildTryBegin`
  - `m2except_BuildTryEnd`
  - `m2except_BuildCatchBegin`
  - `m2except_BuildCatchEnd`
- Uses GCC `tree` and `location_t` throughout.

## Control flow
- No runtime flow in the header.
- The API expresses a staged try/catch builder protocol rather than a single monolithic emitter.

## Dependencies
- Depends on prior visibility of GCC `tree` and `location_t`.
- Mirrors `m2except.def` for Modula-2 callers and `m2except.cc` for implementation.

## Integration points
- Included by gm2 implementation files that need EH support.
- The comments explicitly anchor the builders to C++ constructs such as `catch (...)`, documenting the intended ABI and tree-shape compatibility.

## Risks
- The header does not signal that initialization is mandatory before any builder calls.
- The API surface is intentionally thin, so many semantic assumptions live only in the implementation.

## Test/build signals
- No tests in this file.
- Build correctness depends on consistent statement-code definitions and EH runtime linkage supplied elsewhere in GCC.
