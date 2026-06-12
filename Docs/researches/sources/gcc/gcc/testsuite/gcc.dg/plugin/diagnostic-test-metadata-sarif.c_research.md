# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-metadata-sarif.c

## Purpose
- Checks how plugin-supplied diagnostic metadata is rendered in SARIF file output.
- The semantic trigger is a `gets` call that the plugin annotates with CWE and coding-rule metadata.

## Important APIs/Data Structures
- The critical source-side trigger is `gets`; the plugin turns that into a warning carrying `CWE-242` and rule `STR34-C`.
- Formatter-specific expectations cover bracketed text, HTML badges, or SARIF taxa and extension records.

## Control Flow
- Compilation reaches the `gets` call, the plugin emits `warning_meta`, and the chosen formatter serializes both the message and the metadata payload.
- Formatted variants then invoke a Python validator; the plain-text file matches the bracketed metadata inline.

## Dependencies
- Depends on `diagnostic_plugin_test_metadata.cc` and the selected diagnostics backend.
- The HTML variant also enables caret and line-number output so the validator can inspect the rendered locus table.

## Integration Points
- Direct consumer of `diagnostic_plugin_test_metadata.cc`.
- Structured validation is delegated to `diagnostic-test-metadata-sarif.py`.

## Risks
- Renderer contracts differ across text, HTML, and SARIF, so one metadata change can fail only one variant.
- The trigger is intentionally narrow: if the plugin stops keying on `gets`, the whole harness goes silent.

## Test/Build Signals
- The core expected warning is `never use 'gets'` with metadata attached.
- The file also runs `diagnostic-test-metadata-sarif.py`.
