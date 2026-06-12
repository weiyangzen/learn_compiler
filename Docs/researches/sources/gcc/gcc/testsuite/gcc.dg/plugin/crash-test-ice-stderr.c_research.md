# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-stderr.c

## Purpose
Checks the traditional stderr wording for an injected internal compiler error.

## Important APIs/Data Structures
- Key callable symbols: `inject_ice`, `test_1`.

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
