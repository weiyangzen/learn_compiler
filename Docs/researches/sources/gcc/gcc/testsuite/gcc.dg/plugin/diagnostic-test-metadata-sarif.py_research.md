# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-metadata-sarif.py

## Purpose
- Validates SARIF output for plugin-supplied metadata.
- Checks both result-level taxa and the plugin's tool-extension record.

## Important APIs/Data Structures
- Defines `sarif`, `test_basics`, `test_plugin_metadata`, and `test_result`.
- Important structures are `runs`, `extensions`, `results`, and `result['taxa']`.

## Control Flow
- The validator parses the SARIF file, checks schema/version, then asserts one extension component and one warning result.
- It verifies that the result points at taxon `242` under the `cwe` tool component.

## Dependencies
- Depends on `pytest`, the testsuite SARIF helper, and the SARIF file emitted by `diagnostic-test-metadata-sarif.c`.
- Assumes GCC models plugin provenance as an extension component.

## Integration Points
- Consumes output from `diagnostic_plugin_test_metadata.cc` and is the only listed file here that explicitly checks the plugin extension record.
- Complements the HTML validator by checking machine-readable metadata rather than DOM presentation.

## Risks
- A change in SARIF plugin modeling could fail the extension assertions while leaving the warning text unchanged.
- Only one taxon is checked, so extra metadata attachments are not exhaustively covered.

## Test/Build Signals
- Run after `verify-sarif-file` via `run-sarif-pytest`.
- Success requires SARIF `2.1.0`, one extension named `diagnostic_plugin_test_metadata`, and a warning result with taxon `242`.
