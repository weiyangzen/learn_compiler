# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-error.cc

## Purpose
Verifies the most basic C++ wrapper flow for emitting a single error diagnostic with source range highlighting.

## Important APIs/Data Structures
Uses `libgdiagnostics::manager`, wrapper file/location objects, and a `libgdiagnostics::diagnostic` returned from `begin_diagnostic`. Key methods are `new_file`, `add_text_sink`, `new_location_from_file_line_column`, `new_location_from_range`, `set_location`, and `finish`.

## Control Flow
`main` constructs a manager, defines one file, registers a text sink, builds a range around `PRINT "hello world!";`, emits an error diagnostic saying it cannot find `foo`, and exits. The dg directives compare the stderr line and caret underline.

## Dependencies
Depends on `libgdiagnostics++.h` and GCC dg comment directives.

## Integration Points
Acts as the wrapper-level analogue to `test-error.c`. It checks that C++ bindings produce the same surface diagnostic behavior without using the shared C test helpers or SARIF machinery.

## Risks
This test covers only text output, so wrapper code that mishandles SARIF sink configuration would not be caught here. It also depends on exact range endpoints and output formatting.

## Test/Build Signals
Passing indicates basic wrapper construction, range creation, and text emission are functioning. Failure narrows quickly to wrapper binding or formatting regressions rather than complex grouped-diagnostic logic.
