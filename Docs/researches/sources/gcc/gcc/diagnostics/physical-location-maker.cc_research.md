# Research: sources/gcc/gcc/diagnostics/physical-location-maker.cc

## Purpose
`physical-location-maker.cc` implements a convenience utility for synthesizing `location_t` values from filename, line, and column coordinates. It is explicitly positioned as a flexible but inefficient alternative to manipulating GCC line maps directly.

## Important APIs/Data Structures
- `physical_location_maker::new_location_from_file_and_line`: ensures a line map exists, then returns the position for column `0`.
- `physical_location_maker::new_location_from_file_line_column`: same flow, but preserves a caller-supplied 1-based column.
- `ensure_linemap_for_file_and_line`: mutates the `line_maps` table to enter or rename files and to start the requested line.
- `m_line_table`: borrowed pointer to the global or caller-owned line map state.

## Control Flow
- Both public constructors funnel through `ensure_linemap_for_file_and_line`.
- `ensure_linemap_for_file_and_line` branches on whether any ordinary maps exist:
  - first map: `linemap_add(..., LC_ENTER, ...)`
  - later map for a new file or earlier line: `linemap_add(..., LC_RENAME_VERBATIM, ...)` and reset `included_from`
  - always: `linemap_line_start(...)` for the requested line
- The public methods then call `linemap_position_for_column` to obtain the final `location_t`.

## Dependencies
- Includes `cpplib.h` for line-map APIs and `diagnostics/dumping.h` indirectly for surrounding diagnostics infrastructure.
- Relies on GCC line-map macros such as `LINEMAPS_ORDINARY_USED` and `LINEMAPS_LAST_ORDINARY_MAP`.

## Integration Points
- Useful for tests or ad hoc diagnostics code that needs source coordinates without owning a parser pipeline.
- Can feed locations into `rich_location`, path events, or SARIF conversion code in this subset.

## Risks
- The file itself warns that this approach is inefficient relative to direct line-map handling.
- File comparison uses pointer identity (`last_map->to_file != filename`), so caller string lifetime and interning assumptions matter.
- Line-map mutation is stateful; repeated calls can affect later location computations if the shared `line_maps` table is reused broadly.

## Test/Build Signals
- No local selftests are present in this file.
- The implementation is simple and assertion-light, so regressions would likely surface through higher-level diagnostics or SARIF/selftest consumers rather than unit coverage here.
