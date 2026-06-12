# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-nested-write-through-null-sarif.py

## Purpose
Pytest verifier for the nested write-through-null SARIF output.

## Important APIs/Data Structures
- Key callable symbols: `sarif`, `test_execution_failed`, `test_notification`.
- Pytest entry points: `sarif`, `test_execution_failed`, `test_notification`.
- Imported helpers: `from sarif import *`, `import pytest`, `import re`.

## Control Flow
Pytest fixtures load generated SARIF or HTML artifacts from the environment, then the test functions assert schema/version data, notification layout, locations, and other serialized diagnostics details.

## Dependencies
- Source-level dependencies: `from sarif import *`, `import pytest`, `import re`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-nested-write-through-null.c`.

## Risks
- The assertions are tightly coupled to serialized SARIF/HTML schema details and to helper-library accessors imported at runtime.

## Test/Build Signals
- Harness mode: `compile`.
