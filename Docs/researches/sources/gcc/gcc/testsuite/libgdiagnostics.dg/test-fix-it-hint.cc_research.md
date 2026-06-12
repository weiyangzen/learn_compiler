# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-fix-it-hint.cc

## Purpose
Provides the C++ wrapper version of the fix-it hint test, ensuring wrapper APIs can attach replacements and emit textual patches.

## Important APIs/Data Structures
Uses `libgdiagnostics::manager`, `make_range` from `test-helpers++.h`, and the wrapper diagnostic object. Key methods are `new_file`, `add_text_sink`, `begin_diagnostic`, `set_location`, `add_fix_it_hint_replace`, `finish`, and `write_patch`.

## Control Flow
`main` constructs a manager, adds a text sink, creates a source range over `colour`, emits one error diagnostic with a replacement hint, calls `write_patch(stderr)`, and exits. Dg directives assert both the highlighted text output and a representative unified diff hunk.

## Dependencies
Depends on `libgdiagnostics++.h`, `test-helpers++.h`, and dg directives.

## Integration Points
Acts as parity coverage for the C++ bindings relative to `test-fix-it-hint.c`. It validates wrapper-level patch generation but does not set up or verify SARIF output.

## Risks
The absence of SARIF validation means a wrapper bug specific to structured sinks would not appear here. As with the C version, patch formatting changes can break the test even if the edit semantics remain correct.

## Test/Build Signals
Passing shows that wrapper-based diagnostics can carry replacement hints through both text rendering and patch generation. It is the main C++ fix-it smoke/regression signal in this subset.
