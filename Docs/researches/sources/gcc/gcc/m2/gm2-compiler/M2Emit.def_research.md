# Research: sources/gcc/gcc/m2/gm2-compiler/M2Emit.def

## Purpose
This module is the thin bridge from Modula-2 frontend diagnostics into GCC's location-aware emission machinery, while still supporting gm2 tool variants outside `cc1gm2`.

## Important APIs/Data Structures
The API exposes `EmitError(error, note: BOOLEAN; token: CARDINAL; message: String)`, `InternalError(message: ARRAY OF CHAR)`, and two location factories: `UnknownLocation()` and `BuiltinsLocation()`, both returning `gcctypes.location_t`.

## Control Flow
Normal diagnostics flow through `EmitError`, which chooses the proper backend emission path based on whether the event is an error or note and on the current tool context. Fatal compiler failures use `InternalError`. The location helpers supply stable sentinel locations when no token-derived location is available or when reporting builtin-originated entities.

## Dependencies
It depends on `DynamicStrings.String` and GCC's `location_t`.

## Integration Points
This module integrates lexical token numbering and gm2 string diagnostics with GCC proper. It complements `M2Error`, which builds higher-level error objects and delayed messages before final emission.

## Risks
A split backend path between `cc1gm2` and standalone gm2 tools can drift over time. Token-to-location mismatches or misuse of sentinel locations would degrade user-facing diagnostics without necessarily breaking compilation.

## Test/Build Signals
Key signals are correctly located errors, sensible output for unknown/builtin locations, and consistent behavior between GCC-integrated and standalone tool modes. Build breakage would typically follow GCC API changes around `location_t`.
