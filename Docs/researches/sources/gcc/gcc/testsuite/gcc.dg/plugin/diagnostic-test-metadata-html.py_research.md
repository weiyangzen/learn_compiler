# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-metadata-html.py

## Purpose
- Validates the HTML serialization of metadata-bearing warnings.
- Checks both the warning card and the metadata widget linking to CWE and rule identifiers.

## Important APIs/Data Structures
- Uses the `html_tree` fixture and one `test_metadata` function.
- Important DOM nodes are the warning banner, the quoted `gets` span, the `gcc-metadata` container, and the rendered source-locus table.

## Control Flow
- Pytest loads the HTML report, confirms the warning card classes, and then verifies that metadata items resolve to the expected labels and URLs.
- It also checks source and annotation rows, ensuring metadata rendering did not bypass ordinary locus output.

## Dependencies
- Depends on `pytest`, the `htmltest` helper module, and the HTML artifact from `diagnostic-test-metadata-html.c`.
- Assumes stable CSS-class names and DOM nesting in GCC's HTML diagnostics backend.

## Integration Points
- Consumes output from `diagnostic_plugin_test_metadata.cc` through the HTML harness.
- The asserted links tie directly back to the plugin constants `242` and `https://example.com/`.

## Risks
- The validator is tightly coupled to DOM layout, so non-semantic markup refactors can break it.
- It checks one diagnostic card only, not aggregation of multiple metadata-bearing results.

## Test/Build Signals
- Executed via `run-html-pytest`.
- Success requires visible metadata links for `CWE-242` and `STR34-C` plus the expected warning-card styling.
