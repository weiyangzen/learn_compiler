# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2.2.c

## Purpose
Checks SARIF 2.2 prerelease emission when the injected ICE originates in an included header and related-location links become available.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The TU itself is intentionally tiny: it calls one sentinel function that the crash plugin recognizes. The interesting control flow then happens in the plugin and in the DejaGNU post-processing that inspects stderr, SARIF, or HTML output.

## Dependencies
- Source-level dependencies: `#include "crash-test-ice-in-header.h"  /* { dg-ice "" } */`.
- Key harness options: `-fdiagnostics-set-output=sarif:version=2.2-prerelease`; `-fno-report-bug`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2_2.py`.
- Integration point: this TU is meaningful only when compiled with the matching plugin or diagnostic output mode requested by its `dg-options`.
- The DejaGNU `dg-final` actions add a second integration layer by scanning assembler, SARIF, HTML, or saved temporary files after compilation.

## Risks
- The test is brittle with respect to diagnostic wording, caret placement, and note ordering; seemingly harmless message refactors can break it.
- The source often does very little by itself; failures may come from plugin registration, output serialization, or test harness post-processing rather than C semantics.

## Test/Build Signals
- Harness mode: `compile`.
- Inline expectations: 1 regexp checks.
- Post-build checks: `/* { dg-final { verify-sarif-file "2.2" } }`; `{ dg-final { run-sarif-pytest crash-test-ice-in-header-sarif-2.2.c "crash-test-ice-in-header-sarif-2_2.py" } } */`.
