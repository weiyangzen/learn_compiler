# Research: sources/bison/data/skeletons/location.cc

## Purpose
`location.cc` is the reusable C++ location/position skeleton. It defines the m4 machinery and emitted C++ types for source-file positions and source ranges, including optional compatibility output files for older layouts and configurable include/guard names.

## Important APIs/Data Structures
- `b4_location_file`, `b4_location_include`, `b4_location_path`, and `b4_position_file` control whether standalone location/position headers are generated and how they are named or included.
- `b4_location_define` is the main macro; it emits two C++ classes:
  - `position`, holding `filename`, `line`, and `column`.
  - `location`, holding `begin` and `end` positions.
- `position` APIs include constructors/`initialize`, `lines`, `columns`, arithmetic operators, optional comparison operators, and stream output.
- `location` APIs include constructors/`initialize`, `step`, `lines`, `columns`, range/arithmetic operators, optional comparison operators, and stream output.

## Control Flow
- The file first validates `%define api.location.file` and derives include/guard names when a separate location file is requested.
- It conditionally defines `b4_position_file` for backward-compatibility output in older header modes.
- `b4_location_define` encapsulates the full emitted C++ class bodies and helper operators.
- If `b4_position_file` is enabled, it emits a compatibility header that now simply redirects users to the generated location header.
- If `b4_location_file` is enabled, it emits the actual location header with include guards, `<iostream>`, `<string>`, namespace wrappers, and the `position`/`location` definitions.

## Dependencies
- Relies on surrounding C++ skeleton macros: `%define` accessors, header/path helpers, `b4_null_define`, namespace wrappers, and version checks.
- Uses standard C++ library headers `<iostream>` and `<string>`.
- Consumes configuration values such as `api.filename.type`, initial line/column defaults, and optional `define_location_comparison`.

## Integration Points
- Included by `lalr1.cc` and `glr2.cc` when C++ parser locations are enabled, either inline or as a generated support header.
- The generated `location_type` becomes part of parser APIs, semantic action macros (`@$`, `@n`), diagnostics, and token/value wrappers.
- Compatibility output for `position.hh` exists specifically to reduce build-break risk for older consumers still including legacy headers.

## Risks
- This file straddles two modes: embedded definitions versus separate generated headers. Regressions often appear only in one mode.
- Stream formatting and comparison semantics are part of user-visible diagnostics; changes can silently alter test baselines.
- The compatibility story is version-sensitive, so path/include handling mistakes can break downstream builds in subtle include-order ways.

## Test/Build Signals
- Useful signals include generating parsers with locations enabled both with embedded declarations and with external `api.location.file` output.
- Backward-compatibility coverage should verify that `position.hh` stubs still point users at the right header.
- Any C++ compile failure in generated code that references `location_type`, `position`, `YYLLOC_DEFAULT`, or location streaming usually traces back to this skeleton or its surrounding macros.
