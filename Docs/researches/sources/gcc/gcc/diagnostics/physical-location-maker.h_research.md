# Research: sources/gcc/gcc/diagnostics/physical-location-maker.h

## Purpose
`physical-location-maker.h` declares a small helper for creating `location_t` values on demand from plain file/line/column data. It exists to make occasional synthetic source locations easier to produce than direct line-map programming.

## Important APIs/Data Structures
- `diagnostics::physical_location_maker`: stateful helper bound to a `line_maps *`.
- `new_location_from_file_and_line(const char *, int)`: create a line-based location.
- `new_location_from_file_line_column(const char *, int, int)`: create a location with a 1-based column.
- `ensure_linemap_for_file_and_line(const char *, int)`: private helper that guarantees the underlying line-map state can represent the requested coordinate.

## Control Flow
- The header exposes two public creation entry points and centralizes shared mutation behind the private `ensure_linemap_for_file_and_line`.
- The actual mutation and lookup logic is implemented in `physical-location-maker.cc`.

## Dependencies
- Depends on GCC core types such as `line_maps` and `location_t`, supplied via includers rather than by direct includes here.
- Lives under `namespace diagnostics`, aligning it with the rest of the diagnostic subsystem.

## Integration Points
- Test fixtures and diagnostic emitters can use this helper to fabricate source coordinates for paths, notes, and source printing.
- Its outputs are compatible with `rich_location`, file-cache lookups, and SARIF location generation in the listed files.

## Risks
- The class mutates shared line-map state, so it is not a pure converter.
- The header does not enforce ownership or thread-safety of `m_line_table`; callers must manage those concerns externally.
- Because the implementation is intentionally convenience-first, code that calls it in hot paths may incur avoidable overhead.

## Test/Build Signals
- No direct test declarations are present here.
- The narrow API surface suggests the main build signal is whether downstream diagnostics code can consume the generated `location_t` values correctly.
