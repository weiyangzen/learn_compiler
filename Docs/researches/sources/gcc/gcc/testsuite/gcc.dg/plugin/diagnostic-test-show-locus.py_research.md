# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-show-locus.py

## Purpose
- Validates the HTML export of selected show-locus cases, especially wide-line rulers and fix-it rendering.
- Covers structure that would be awkward to assert robustly with raw stderr regexps alone.

## Important APIs/Data Structures
- Defines `html_tree`, helper `get_ruler_text`, and tests for the wide-line, insert, remove, replace, and newline-insertion cases.
- Important DOM contracts are ruler header rows, `line-span` bodies, and annotation rows carrying fix-it text.

## Control Flow
- The validator parses the HTML file, reconstructs ruler rows, and then checks quoted source and annotation rows against the expected text-art rendering.
- That proves the HTML serializer preserved the same logical caret and fix-it information as the text backend.

## Dependencies
- Depends on `pytest`, the `htmltest` helper module, and the HTML artifact emitted from `diagnostic-test-show-locus-bw-line-numbers.c`.
- Assumes the current table-based HTML layout for source-locus rendering.

## Integration Points
- Consumes output from `diagnostic_plugin_test_show_locus.cc` through one representative HTML harness.
- It focuses on wide-line and fix-it subcases rather than every named-function case in the plugin.

## Risks
- The validator asserts exact line text and spacing, so even minor layout churn can break it.
- It does not cover colorized HTML or no-label modes.

## Test/Build Signals
- Executed via `run-html-pytest`.
- Success requires correct ruler rows for the wide-line case and correct annotation rows for insert/remove/replace/newline insertion cases.
