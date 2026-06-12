# Research: sources/gcc/gcc/m2/gm2-gcc/m2spellcheck.h

## Purpose
`m2spellcheck.h` is the C/C++ declaration surface for the Modula-2 spellcheck wrapper.

## Important APIs/data structures
- Declares:
  - `m2spellcheck_InitCandidates`
  - `m2spellcheck_Push`
  - `m2spellcheck_KillCandidates`
  - `m2spellcheck_FindClosestCharStar`
- Uses opaque `void *` / `void **` handles instead of exposing the `Candidates` struct.
- Uses the standard gm2 `EXTERN` linkage macro pattern.

## Control flow
- No runtime logic exists in the header.
- Its only role is to make the opaque lifecycle and lookup functions visible to C/C++ callers and to the implementation file itself.

## Dependencies
- Depends on consumers already seeing the needed basic GCC and C types.
- Depends on `m2spellcheck.cc` for implementation.

## Integration points
- Bridges C++ implementation and any C/C++ frontend code using spellcheck suggestions.
- Mirrors the `.def` module’s handle-based interface closely, which simplifies cross-language consistency.

## Risks
- Opaque `void *` handles prevent compile-time misuse detection.
- The API exposes ownership conventions only by naming, not by types.

## Test/build signals
- Build signal is straightforward header inclusion and linkage.
- Runtime signal is successful candidate allocation, lookup, and destruction.
