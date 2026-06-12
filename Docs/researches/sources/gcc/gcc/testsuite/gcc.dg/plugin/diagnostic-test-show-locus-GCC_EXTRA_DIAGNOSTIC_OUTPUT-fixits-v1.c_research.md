# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-show-locus-GCC_EXTRA_DIAGNOSTIC_OUTPUT-fixits-v1.c

## Purpose
- Exercises source-locus rendering in the `GCC_EXTRA_DIAGNOSTIC_OUTPUT=fixits-v1` side-channel format.
- Checks parseable fix-it lines for insert, remove, replace, newline insertion, and mutually exclusive suggestions.

## Important APIs/Data Structures
- The source files define named functions whose bodies serve as anchors for `diagnostic_plugin_test_show_locus.cc` rather than as meaningful runtime logic.
- Expectations are encoded with `dg-warning`, regexp checks, and multiline-output blocks that lock down carets, labels, rulers, and fix-it displays.

## Control Flow
- Compilation builds the functions, the plugin detects their names, and emits hard-coded diagnostics relative to each function's start line.
- DejaGnu then matches stderr directly, or for the HTML-export case dispatches to a Python validator.

## Dependencies
- Depends on `diagnostic_plugin_test_show_locus.cc`, whose header comment explains the single-line-map constraint and the ban on macros in these tests.
- Mode selection comes from flags such as `-fdiagnostics-show-caret`, `-fdiagnostics-generate-patch`, `-fplugin-arg-diagnostic_plugin_test_show_locus-color`, or the `GCC_EXTRA_DIAGNOSTIC_OUTPUT` environment variable.

## Integration Points
- All of these files are scenario drivers for the same plugin implementation.
- Verification stays inline through regexps and multiline-output blocks.

## Risks
- These tests are extremely sensitive to line/column math because the plugin synthesizes `location_t` values from hard-coded offsets.
- A line-map or pretty-printing change can create broad failures across many files.

## Test/Build Signals
- All variants compile with `-O` plus formatter-specific flags.
- Success ranges from exact caret-art matching to parseable fix-it lines or unified-diff expectations, depending on the file.
