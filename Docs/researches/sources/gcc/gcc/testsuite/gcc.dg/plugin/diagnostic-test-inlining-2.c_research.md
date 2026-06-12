# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-inlining-2.c

## Purpose
- Exercises how GCC prints inline-call provenance around a plugin-emitted warning.
- This variant checks the same inline chain plus nested macro-expansion notes from `INNER_WARNING` and `OUTER_WARNING`.

## Important APIs/Data Structures
- The only source-facing API is `extern void __emit_warning (const char *message);`.
- DejaGnu expectations mix direct warning text with `In function ... inlined from ...` context lines.

## Control Flow
- Compilation builds a small call graph, the plugin warns at the helper call, and GCC attaches the current inline ancestry to the diagnostic.
- The harness succeeds only if both the warning text and the inline-provenance narration match.

## Dependencies
- Depends on `diagnostic_plugin_test_inlining.cc` and standard caret rendering.
- Compiler flags are `-Wno-attributes -fdiagnostics-show-caret`.

## Integration Points
- Direct consumer of `diagnostic_plugin_test_inlining.cc`.
- The macro-heavy variant also tests interaction between inline provenance and macro-expansion notes in one output stream.

## Risks
- Inlining provenance is sensitive to optimization and source-location policy.
- The harnesses each cover one narrow pattern rather than multiple warnings per inline stack.

## Test/Build Signals
- Built with `-Wno-attributes -fdiagnostics-show-caret`.
- Pass condition is exact matching of the inline chain and the caret-backed warning line.
