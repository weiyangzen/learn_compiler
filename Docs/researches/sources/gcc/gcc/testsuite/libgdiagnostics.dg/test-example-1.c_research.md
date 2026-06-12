# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-example-1.c

## Purpose
Serves as a minimal usage example for libgdiagnostics, showing the smallest practical sequence needed to allocate a manager, add a text sink, emit an error, and clean up.

## Important APIs/Data Structures
Defines a file-scope `diagnostic_manager *diag_mgr` and helper functions `init_diagnostics`, `finish_diagnostics`, and `do_stuff`. Uses `diagnostic_manager_new`, `diagnostic_manager_add_text_sink`, `diagnostic_begin`, `diagnostic_finish`, and `diagnostic_manager_release`.

## Control Flow
`main` calls initialization, emits one error in `do_stuff`, then tears down diagnostics. The diagnostic message is not tied to a source location, so output is purely program-name plus level plus text.

## Dependencies
Depends directly on `libgdiagnostics.h` and the dg regexp expectation at the bottom of the file.

## Integration Points
This file is more tutorial-like than the other tests and can be read as a baseline sample for clients embedding libgdiagnostics. It demonstrates only text-sink usage, not SARIF or patch generation.

## Risks
Because it omits file and location metadata, it does not exercise range rendering, snippet capture, or structured-output paths. It is therefore useful as a smoke test but weak as coverage for richer features.

## Test/Build Signals
Passing shows that the most basic manager lifecycle and message formatting work. It is a low-complexity build signal for API availability and sink wiring.
