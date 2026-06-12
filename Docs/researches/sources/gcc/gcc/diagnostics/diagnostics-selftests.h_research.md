# Research: sources/gcc/gcc/diagnostics/diagnostics-selftests.h

## Purpose
Declares the diagnostics selftest entry points so they can be wired together without pulling test implementation files into unrelated compilation units.

## Important APIs/Data Structures
Declares `run_diagnostics_selftests()` and the alphabetized list of individual suite functions such as `changes_cc_tests`, `context_cc_tests`, `digraphs_cc_tests`, and SARIF/source-printing-related tests.

## Control Flow
There is no runtime logic here. The header exists so aggregators can invoke the appropriate test families when `CHECKING_P` is enabled.

## Dependencies
Guarded entirely by `CHECKING_P`; this keeps selftest declarations out of non-checking builds.

## Integration Points
Included by `diagnostics-selftests.cc` and by any language-specific harness that wants to call a subset of diagnostics selftests, notably `context_cc_tests`.

## Risks
Because the declarations are maintained manually, stale prototypes or missing new suites can silently reduce test coverage. The alphabetical comment convention is a lightweight maintenance aid rather than an enforced rule.

## Test/Build Signals
This header itself is part of the selftest build surface. If a diagnostics implementation file adds a new suite and does not appear here, it likely will not be reachable from the main diagnostics selftest driver.
