# Research: sources/gcc/gcc/m2/gm2-gcc/m2spellcheck.def

## Purpose
`m2spellcheck.def` is the Modula-2 definition module for the spellcheck wrapper implemented in `m2spellcheck.cc`.

## Important APIs/data structures
- Imports `ConstCharStar` from `CDataTypes` and `ADDRESS` from `SYSTEM`.
- Defines opaque handle type:
  - `Candidates = ADDRESS`
- Exposes:
  - `InitCandidates () : Candidates`
  - `Push (cand: Candidates; str: ConstCharStar)`
  - `KillCandidates (VAR cand: Candidates)`
  - `FindClosestCharStar (cand: Candidates; name: ConstCharStar) : ConstCharStar`

## Control flow
- No executable logic is present.
- The module defines the ownership model expected by callers:
  - allocate a handle
  - push strings
  - query closest match
  - destroy the handle and clear it through `VAR`

## Dependencies
- Depends on the foreign binding machinery and on `m2spellcheck.cc` using compatible opaque-pointer semantics.

## Integration points
- Enables Modula-2 code to use the GCC-backed suggestion mechanism without exposing C++ containers or allocation details.
- The `VAR cand` destructor signature mirrors the C implementation that nulls the caller-owned handle.

## Risks
- The handle is completely opaque, so misuse cannot be type-checked on the Modula-2 side.
- Any mismatch between the C++ `void **` destroy API and Modula-2 `VAR` lowering would be serious, though the interface is clearly designed to align.

## Test/build signals
- Build signal is successful import and foreign-call code generation.
- Runtime signal is correct lifecycle behavior and non-crashing suggestion lookup.
