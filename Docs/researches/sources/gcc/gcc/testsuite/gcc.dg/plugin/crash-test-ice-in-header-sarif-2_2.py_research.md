# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2_2.py

## Purpose
Pytest verifier for the SARIF 2.2 header-origin ICE case.

## Important APIs/Data Structures
- Key callable symbols: `sarif`, `test_basics`, `test_no_result`, `test_notification`.
- Pytest entry points: `sarif`, `test_basics`, `test_no_result`, `test_notification`.
- Imported helpers: `from sarif import *`, `import pytest`.

## Control Flow
Pytest fixtures load generated SARIF or HTML artifacts from the environment, then the test functions assert schema/version data, notification layout, locations, and other serialized diagnostics details.

## Dependencies
- Source-level dependencies: `from sarif import *`, `import pytest`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-ice-in-header-sarif-2.2.c`.

## Risks
- The assertions are tightly coupled to serialized SARIF/HTML schema details and to helper-library accessors imported at runtime.

## Test/Build Signals
- Harness mode: `compile`.
