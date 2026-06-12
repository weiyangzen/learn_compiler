# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-write-through-null-sarif.c

## Purpose
Validates SARIF emission for a crash plugin path that segfaults by writing through null.

## Important APIs/Data Structures
- Key callable symbols: `inject_write_through_null`, `test_inject_write_through_null`.

## Control Flow
The TU itself is intentionally tiny: it calls one sentinel function that the crash plugin recognizes. The interesting control flow then happens in the plugin and in the DejaGNU post-processing that inspects stderr, SARIF, or HTML output.

## Dependencies
- Key harness options: `-fdiagnostics-format=sarif-file`; `-fno-report-bug`.

## Integration Points
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.
- The DejaGNU `dg-final` actions add a second integration layer by scanning assembler, SARIF, HTML, or saved temporary files after compilation.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 regexp checks.
- Post-build checks: `/* { dg-final { verify-sarif-file } } */`; `{ dg-final { scan-sarif-file "\"version\": \"2.1.0\"" } }`; `{ dg-final { scan-sarif-file "\"runs\": \\\[" } }`.
