# Research: sources/gcc/gcc/m2/gm2-gcc/m2assert.cc

## Purpose
`m2assert.cc` implements a location-integrity assertion helper for the GM2 GCC bridge. It validates that non-special source locations survive `M2Options_OverrideLocation` unchanged.

## Important APIs/Data Structures
- Exported function: `m2assert_AssertLocation(location_t location)`.
- Uses GCC constants `BUILTINS_LOCATION` and `UNKNOWN_LOCATION`.
- Depends on `M2Options_OverrideLocation` for corruption detection.

## Control Flow
The function has a short guard-style flow:
1. Ignore `BUILTINS_LOCATION` and `UNKNOWN_LOCATION`, which the compiler uses internally.
2. For all other locations, call `M2Options_OverrideLocation`.
3. Raise `internal_error` if the override logic changes the supplied location, treating that as corruption.

## Dependencies
- Includes `gcc-consolidation.h`, `gm2-lang.h`, `m2-tree.h`, `m2assert.h`, and `m2options.h`.
- Depends on GCC diagnostic/internal-error machinery and GM2 location override logic.

## Integration Points
- Intended for defensive checks anywhere GM2 bridge code manipulates GCC `location_t` values.
- Works with the assertion macros in `m2assert.h` to provide location-specific validation beyond generic condition checks.

## Risks
- The corruption heuristic assumes `M2Options_OverrideLocation` must be identity for valid locations in this context.
- `internal_error` is intentionally fatal, so misuse in benign edge cases would stop the compiler.

## Test/Build Signals
- Build signal: must compile against GCC location APIs and `M2Options`.
- Useful regression coverage would include valid locations, builtins/unknown locations, and any option path that intentionally overrides locations.
