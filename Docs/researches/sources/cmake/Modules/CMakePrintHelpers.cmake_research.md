# Research: sources/cmake/Modules/CMakePrintHelpers.cmake

## Purpose
- Supplies lightweight debugging helpers for printing variable values and selected properties of targets, sources, directories, tests, or cache entries.

## Important APIs/Data Structures
- `cmake_print_variables([vars...])` formats `name="value"` pairs into one `message(STATUS ...)` line.
- `cmake_print_properties(... PROPERTIES ...)` enforces exactly one mode among `TARGETS`, `SOURCES`, `TESTS`, `DIRECTORIES`, and `CACHE_ENTRIES`, then prints each requested property.
- Internal parser state is carried in `CPP_*` and `CPPMODE_*` variables produced by `cmake_parse_arguments`.

## Control Flow
- `cmake_print_properties` first validates that `PROPERTIES` exists, reparses the remaining arguments to determine exactly one scope keyword, and rejects unknown or multiple modes.
- For targets, it explicitly checks existence before querying properties. For each property it uses `get_property(... SET)` to distinguish unset from empty values and prints `<NOTFOUND>` when absent.
- Both helpers only emit status messages; they do not modify cache or build graph state.

## Dependencies
- Uses `cmake_parse_arguments`, `get_property`, `TARGET` existence checks, and normal status messaging.

## Integration Points
- Meant to be included ad hoc in project code or diagnostics-oriented helper modules when debugging generator expressions, imported targets, or source-file metadata.

## Risks
- Output is informational only, so scripts that scrape these messages may become brittle if formatting changes.
- The target-existence check is special-cased; other modes assume callers pass valid items and may show confusing `<NOTFOUND>` output for typos.

## Test/Build Signals
- The module’s effect is entirely in configure-time `STATUS` output.
- Incorrect invocation yields immediate `FATAL_ERROR` diagnostics for missing `PROPERTIES`, missing scope keywords, or multiple scopes.
