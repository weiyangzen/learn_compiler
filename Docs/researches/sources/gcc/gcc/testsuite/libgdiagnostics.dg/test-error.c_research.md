# Research: sources/gcc/gcc/testsuite/libgdiagnostics.dg/test-error.c

## Purpose
Tests the simplest C-path libgdiagnostics error emission and uses it as a producer for SARIF validation.

## Important APIs/Data Structures
Relies on `begin_test`/`end_test` from `test-helpers.h` to allocate a shared `diagnostic_manager`, main file, and SARIF sink. Core APIs are `diagnostic_manager_new_location_from_file_line_column`, `diagnostic_manager_new_location_from_range`, `diagnostic_begin`, `diagnostic_set_location`, and `diagnostic_finish`.

## Control Flow
`main` initializes diagnostics, computes a token range over `#include <foo.h>`, creates one error diagnostic at that range, finishes it with the missing-header message, and tears down via `end_test`. Dg directives then verify stderr text, ensure the SARIF file exists/loads, and run `test-error-c.py`.

## Dependencies
Depends on `libgdiagnostics.h`, `test-helpers.h`, dg harness directives, and the Python verification files.

## Integration Points
This file is the producer for `verify-sarif-file.py` and `test-error-c.py`. It exercises both text and SARIF sinks, making it a canonical baseline test for the suite.

## Risks
The test is deliberately strict about source coordinates and message wording. Any change in quoting rules, token range endpoints, or tool/file naming can break either the stderr regex or SARIF assertions.

## Test/Build Signals
Success demonstrates that a plain hard error flows correctly through sink setup, text formatting, JSON emission, and SARIF semantic checks. It is a strong baseline signal for the C API.
