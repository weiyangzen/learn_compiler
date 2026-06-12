# Research: sources/coccinelle/python/coccilib/report.py

## Purpose
Provides a tiny helper for turning a location and message into a compiler-style text report line.

## Important APIs/Data Structures
Exports `build_report(p, msg)` and `print_report(p, msg="ERROR")`.

## Control Flow
`build_report` formats file, line, and column range into a single string. `print_report` delegates to `build_report` and prints the result.

## Dependencies
No imports or external dependencies.

## Integration Points
Intended for use from embedded Python semantic patch scripts or output helpers that want simple textual diagnostics.

## Risks
The format is fixed and assumes the location object has the needed fields. There is no escaping or structured output option.

## Test/Build Signals
Behavior can be validated with a mock location object and a message string.
