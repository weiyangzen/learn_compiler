# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-write-through-null-stderr.c

## Purpose
Checks the traditional stderr wording for the write-through-null crash path.

## Important APIs/Data Structures
- Key callable symbols: `inject_write_through_null`, `test_inject_write_through_null`.

## Control Flow
The TU itself is intentionally tiny: it calls one sentinel function that the crash plugin recognizes. The interesting control flow then happens in the plugin and in the DejaGNU post-processing that inspects stderr, SARIF, or HTML output.

## Dependencies
- Key harness options: `-fno-report-bug`.

## Integration Points
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 regexp checks.
