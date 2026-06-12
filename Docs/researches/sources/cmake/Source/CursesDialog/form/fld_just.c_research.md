# Research: sources/cmake/Source/CursesDialog/form/fld_just.c

## Purpose
Implements setter/getter support for field justification metadata in the bundled form library.

## Important APIs/Data Structures
The file exports `set_field_just(FIELD*, int)` and `field_just(const FIELD*)`. Valid justification constants are `NO_JUSTIFICATION`, `JUSTIFY_LEFT`, `JUSTIFY_CENTER`, and `JUSTIFY_RIGHT`.

## Control Flow
`set_field_just(...)` validates the requested mode, normalizes null fields to the default field, updates the `just` member only when it changes, and then calls `_nc_Synchronize_Attributes(...)` to refresh the display if needed. `field_just(...)` simply returns the stored mode.

## Dependencies
Depends on `form.priv.h` for normalization and synchronization helpers, plus the justification constants from `form.h`.

## Integration Points
This API underlies any form client needing justified field rendering. The listed C++ curses widgets do not call it directly, but it is part of the public surface of the local form implementation they build on.

## Risks
Justification only makes sense if rendering code elsewhere respects the `just` member, so bugs can span multiple files. Invalid values return `E_BAD_ARGUMENT`, making caller-side validation important.

## Test/Build Signals
Runtime checks should confirm that changing justification updates the rendered field contents as expected. Build signals are limited to successful compilation and linking against `_nc_Synchronize_Attributes(...)`.
