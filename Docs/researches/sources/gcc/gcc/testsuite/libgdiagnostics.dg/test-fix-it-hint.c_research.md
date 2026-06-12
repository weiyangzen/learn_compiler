# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-fix-it-hint.c

## Purpose
Exercises C libgdiagnostics support for fix-it hints, including both user-facing caret output and generated patch text, plus SARIF fix serialization.

## Important APIs/Data Structures
Uses `begin_test`/`end_test` and `make_range` from `test-helpers.h`. Core APIs are `diagnostic_begin`, `diagnostic_set_location`, `diagnostic_add_fix_it_hint_replace`, `diagnostic_finish`, and `diagnostic_manager_write_patch`. The produced fix replaces the token range `colour` with `color`.

## Control Flow
`main` initializes sinks, computes a token range on the return statement, begins one error diagnostic, attaches a replacement fix-it hint, finalizes the message, writes a unified diff patch to `stderr`, and ends the test. Embedded dg directives verify text output, patch header/body fragments, SARIF file creation, and the companion pytest checks.

## Dependencies
Depends on `libgdiagnostics.h`, `test-helpers.h`, GCC dg directives, `verify-sarif-file.py`, and `test-fix-it-hint-c.py`.

## Integration Points
This file is the producer for both patch-generation and SARIF-fix validation. It is a key integration test for bridging human-readable suggestions and machine-consumable edits.

## Risks
Patch text is inherently formatting-sensitive, especially absolute paths and hunk headers. The fix also assumes a single contiguous replacement; more advanced edit strategies would require different assertions.

## Test/Build Signals
Success demonstrates correct text caret rendering, patch emission, JSON file generation, and SARIF fix encoding. It is one of the stronger end-to-end signals in this subset because it spans multiple output formats.
