# Research: sources/gcc/gcc/m2/gm2-gcc/m2linemap.def

## Purpose
`m2linemap.def` is the Modula-2 definition-module interface for gm2 source-location and diagnostic helpers. It lets Modula-2-side code access GCC `location_t` creation, lookup, and message emission without depending on C++ implementation details.

## Important APIs/data structures
- Exports file and line tracking procedures, location constructors, source lookups, and diagnostics.
- Includes both low-level location constructors (`GetLocationColumn`, `GetLocationRange`, `GetLocationBinary`) and high-level reporting procedures (`ErrorAt`, `ErrorAtf`, `WarningAtf`, `NoteAtf`, `internal_error`).
- Imported data types are `ADDRESS` and `location_t`.

## Control flow
- No executable logic exists here.
- The comments imply the expected parser workflow: start file, start line, construct locations, emit diagnostics, and end file.

## Dependencies
- Imports from `SYSTEM` and `gcctypes`.
- Binds to the C implementation in `m2linemap.cc`.

## Integration points
- This is the Modula-2-facing bridge for parser and semantic-analysis code that needs source locations or user-facing diagnostics.
- The `EXPORT QUALIFIED` list makes the intended public surface explicit for module consumers.

## Risks
- The definition module omits `m2linemap_internal_error_at`, which exists in the C header and implementation. That limits Modula-2-side access to the richer location-aware internal-error formatter.
- `ErrorAtf`, `WarningAtf`, and `NoteAtf` are typed here as single-message-address procedures, which matches the simplified public wrappers but hides that the underlying C helpers internally use varargs formatting structures.

## Test/build signals
- No tests in this file.
- Interface synchronization with `m2linemap.h` matters; drift will show up in Modula-2 binding failures rather than localized runtime errors.
