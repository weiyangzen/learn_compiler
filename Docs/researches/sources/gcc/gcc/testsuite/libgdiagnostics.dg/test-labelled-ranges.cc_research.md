# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-labelled-ranges.cc

## Purpose
Exercises the C++ wrapper path for diagnostics with multiple labeled ranges and verifies both text and SARIF output setup from wrapper APIs.

## Important APIs/Data Structures
Uses `libgdiagnostics::manager`, `make_range` from `test-helpers++.h`, and wrapper methods `set_tool_name`, `new_file`, `add_text_sink`, `add_sarif_sink`, `begin_diagnostic`, `set_location`, `add_location_with_label`, and `finish`. It also manages a raw `FILE *sarif_outfile`.

## Control Flow
`main` creates a manager, configures tool name and file, adds text and SARIF sinks, emits one error on the `+` operator, attaches two labeled ranges, finalizes the message, and returns. Dg directives validate stderr layout and run the shared SARIF pytest.

## Dependencies
Depends on `libgdiagnostics++.h`, `test-helpers++.h`, C stdio for the SARIF file handle, and GCC dg hooks.

## Integration Points
This file is a wrapper-level parity test with `test-labelled-ranges.c`. Unlike simpler wrapper tests, it explicitly participates in SARIF generation and shares the same Python validator.

## Risks
It mixes RAII wrappers with manual `FILE *` management and does not close the SARIF file explicitly in the source, relying on process exit behavior. Changes in wrapper sink semantics or annotation ordering can fail the shared validator.

## Test/Build Signals
Passing demonstrates that wrapper APIs can drive both human-readable labeled ranges and SARIF `annotations`. Because it shares the Python validator with the C case, it is also a useful cross-API consistency signal.
