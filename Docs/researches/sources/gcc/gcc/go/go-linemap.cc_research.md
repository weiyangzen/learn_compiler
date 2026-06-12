# Research: sources/gcc/gcc/go/go-linemap.cc

## Purpose
This file implements the Go frontend's `Linemap` abstraction on top of GCC's global line-map machinery. It converts source-file/line/column activity into GCC `location_t` values and back into human-readable strings.

## Important APIs/Data Structures
- `class Gcc_linemap : public Linemap`.
- State field `bool in_file_`.
- Methods: `start_file`, `start_line`, `get_location`, `stop`, `to_string`, `location_file`, `location_line`, `get_predeclared_location`, `get_unknown_location`, `is_predeclared`, `is_unknown`.
- Static frontend singleton slot `Linemap* Linemap::instance_ = NULL`.
- Factory `go_get_linemap()`.

## Control Flow
`start_file` enters a new GCC line-map context, leaving the previous one first if necessary. `start_line` announces a source line width, then `get_location` converts a column into a `Location` backed by `linemap_position_for_column`. `to_string` resolves spelling locations, filters out unknown/predeclared sentinel ranges, strips paths to basenames, and returns `file:line` text. `stop` emits a leave event and clears the `in_file_` flag. The factory returns a fresh `Gcc_linemap`.

## Dependencies
It depends on `go-linemap.h`, `go-gcc.h`, GCC line-map APIs such as `linemap_add`, `linemap_line_start`, `linemap_resolve_location`, `LOCATION_FILE`, `LOCATION_LINE`, global `line_table`, and sentinel constants like `UNKNOWN_LOCATION` and `BUILTINS_LOCATION`.

## Integration Points
`go-lang.cc` acquires an instance via `go_get_linemap()` and passes it into `go_create_gogo`. `go-gcc-diagnostics.cc` later relies on `Location` objects created through this mapping so diagnostics align with GCC's source locations.

## Risks
The implementation uses GCC's global line-table state, so ordering matters. Failing to pair `start_file`/`stop`, or misusing the shared line-table from multiple contexts, would corrupt source locations. `to_string` also intentionally suppresses non-file/simple locations, which may hide richer location kinds if the frontend later expects them.

## Test/Build Signals
Parser and diagnostic tests provide the main signal, especially around file switches, columns, builtin/predeclared locations, and displayed `file:line` formatting. Incorrect line-map sequencing typically shows up as misplaced diagnostics.
