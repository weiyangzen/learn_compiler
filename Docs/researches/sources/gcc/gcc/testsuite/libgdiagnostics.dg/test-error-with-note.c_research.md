# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-error-with-note.c

## Purpose
Demonstrates and tests emission of a primary error plus an associated note using the C libgdiagnostics API, with validation in both text and SARIF sinks.

## Important APIs/Data Structures
Uses shared helpers from `test-helpers.h` for `begin_test`/`end_test`. Core APIs are `diagnostic_manager_new_location_from_file_line_column`, `diagnostic_manager_new_location_from_range`, `diagnostic_manager_begin_group`, `diagnostic_begin`, `diagnostic_set_location`, `diagnostic_finish`, and `diagnostic_manager_end_group`. The diagnostic objects are emitted at `DIAGNOSTIC_LEVEL_ERROR` and `DIAGNOSTIC_LEVEL_NOTE`.

## Control Flow
`main` initializes text and SARIF sinks through `begin_test`, creates one source range over `#include <foo.h>`, begins a diagnostic group, emits an error, emits a note at the same range, ends the group, and then calls `end_test`. Dg directives verify stderr output, JSON file creation, and the companion pytest SARIF assertions.

## Dependencies
Depends on `libgdiagnostics.h`, `test-helpers.h`, GCC dg directives, and the Python validators referenced at the end of the file.

## Integration Points
This is the producer side for `test-error-with-note-c.py` and `verify-sarif-file.py`. It also demonstrates how grouped diagnostics should appear in human-readable and SARIF forms.

## Risks
Grouping behavior is the core contract. If libgdiagnostics changes how notes are attached, this test and its Python validator will fail. It also assumes a stable one-based column convention and exact snippet extraction.

## Test/Build Signals
The file supplies three signals: exact stderr text, existence/parseability of the `.sarif` file, and semantic SARIF validation by pytest. Together they cover both sink formatting and structured output fidelity.
