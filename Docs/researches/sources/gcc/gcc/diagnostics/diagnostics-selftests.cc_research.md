# Research: sources/gcc/gcc/diagnostics/diagnostics-selftests.cc

## Purpose
Provides the top-level entry point for diagnostics-specific selftests and defines which component suites are considered safe to run from the generic diagnostics test harness.

## Important APIs/Data Structures
The only exported behavior is `diagnostics::selftest::run_diagnostics_selftests()`, which dispatches to individual per-file test families such as `color_cc_tests`, `digraphs_cc_tests`, and `changes_cc_tests`.

## Control Flow
Under `CHECKING_P`, the function calls a fixed sequence of selftest suites. It intentionally excludes `context_cc_tests` and documents why: that suite carries language-specific assumptions and is instead run from C/C++-specific test entry points.

## Dependencies
Includes the shared GCC selftest framework and `diagnostics/diagnostics-selftests.h`.

## Integration Points
Acts as the diagnostics subsystem’s aggregation node for selftests. Build/test infrastructure that wants “all generic diagnostics selftests” should call this function instead of discovering individual suites manually.

## Risks
The manual list must stay synchronized with newly added diagnostics component tests. The explicit omission of `context_cc_tests` is also easy to forget when moving or renaming suites.

## Test/Build Signals
This file is itself a test signal: it documents which diagnostics areas have standalone unit-style selftests and which ones need language-aware harnesses.
