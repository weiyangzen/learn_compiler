# Research: sources/gcc/gcc/m2/gm2-gcc/m2range.h

## Purpose
`m2range.h` declares the foreign interface for Modula-2 range-check helper builders. It is a header-only contract file in this work item.

## Important APIs/data structures
- Declares:
  - `M2Range_BuildIfCallWholeHandlerLoc (location_t, tree condition, const char *scope, const char *message)`
  - `M2Range_BuildIfCallRealHandlerLoc (location_t, tree condition, const char *scope, const char *message)`
- Both return GCC `tree` nodes and appear to synthesize conditional handler calls for whole-number and real range failures.
- Uses a simple `EXTERN` macro with `extern "C"` under g++.

## Control flow
- No implementation exists in this header.
- Callers are expected to construct a condition and pass scope/message strings; the implementation elsewhere should return a GCC tree encoding the conditional error-handling action.

## Dependencies
- Requires `location_t` and `tree` from GCC to be visible to the includer.
- Semantically depends on an implementation module not included in this subset.

## Integration points
- Intended to integrate with semantic checking and statement/type builders that need explicit range-check trees.
- The API shape suggests use in diagnostics or runtime-check lowering paths.

## Risks
- Without the implementation file in this subset, exact semantics, side effects, and whether the returned tree must be added to a statement list are inferred rather than proven.
- Raw `const char *` scope/message parameters imply the caller owns string lifetime and formatting discipline.

## Test/build signals
- Build signal is limited to header inclusion correctness.
- Runtime/test signals are not observable from this subset because the implementation file is absent.
