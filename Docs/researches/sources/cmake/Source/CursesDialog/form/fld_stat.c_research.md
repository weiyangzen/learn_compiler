# Research: sources/cmake/Source/CursesDialog/form/fld_stat.c

## Purpose
Implements access to the per-field “changed” status bit for the primary buffer.

## Important APIs/Data Structures
The file exports `set_field_status(FIELD*, bool)` and `field_status(const FIELD*)`. Both operate on the `_CHANGED` bit in `field->status`.

## Control Flow
`set_field_status(...)` normalizes the field and sets or clears `_CHANGED`. `field_status(...)` normalizes the field and returns whether the flag is currently set.

## Dependencies
Depends on `form.priv.h` for normalization and the `_CHANGED` constant. It is a small accessor layer over `FIELD` metadata.

## Integration Points
Driver logic and callers wanting dirty-state awareness use this API to inspect or force change tracking. It complements the higher-level C++ layer, which separately marks CMake cache entries as modified after comparing normalized values.

## Risks
This flag only tracks form-library field state, not application-level persistence or cache synchronization, so callers can easily overinterpret it. There is also no validation around when the bit may be toggled.

## Test/Build Signals
Runtime tests should verify that edits or explicit status changes affect the bit consistently. Build impact is minimal because the file is tiny and self-contained.
