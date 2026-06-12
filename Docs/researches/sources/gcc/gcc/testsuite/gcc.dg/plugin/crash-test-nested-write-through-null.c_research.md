# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-nested-write-through-null.c

## Purpose
Exercises nested diagnostics plus SARIF and HTML output when the crash plugin segfaults inside an already-open error group.

## Important APIs/Data Structures
- Key callable symbols: `inject_write_through_null`, `test_inject_write_through_null`.

## Control Flow
The TU itself is intentionally tiny: it calls one sentinel function that the crash plugin recognizes. The interesting control flow then happens in the plugin and in the DejaGNU post-processing that inspects stderr, SARIF, or HTML output.

## Dependencies
- Key harness options: `-fno-report-bug`; `-fplugin-arg-crash_test_plugin-nested`; `-fdiagnostics-add-output=sarif`; `-fdiagnostics-add-output=experimental-html:javascript=no`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-nested-write-through-null-sarif.py`.
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.
- The DejaGNU `dg-final` actions add a second integration layer by scanning assembler, SARIF, HTML, or saved temporary files after compilation.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 errors, 1 regexp checks.
- Post-build checks: `/* { dg-final { verify-sarif-file } } */`; `{ dg-final { run-sarif-pytest crash-test-nested-write-through-null.c "crash-test-nested-write-through-null-sarif.py" } } */`; `{ dg-final { run-html-pytest crash-test-nested-write-through-null.c "crash-test-nested-write-through-null-html.py" } } */`.
