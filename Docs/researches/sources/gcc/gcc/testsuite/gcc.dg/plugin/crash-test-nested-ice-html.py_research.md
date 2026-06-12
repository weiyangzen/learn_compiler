# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-nested-ice-html.py

## Purpose
Pytest verifier for the nested-ICE HTML diagnostic rendering.

## Important APIs/Data Structures
- Key callable symbols: `html_tree`, `test_results`.
- Pytest entry points: `html_tree`, `test_results`.
- Imported helpers: `from htmltest import *`, `import pytest`.

## Control Flow
Pytest fixtures load generated SARIF or HTML artifacts from the environment, then the test functions assert schema/version data, notification layout, locations, and other serialized diagnostics details.

## Dependencies
- Source-level dependencies: `from htmltest import *`, `import pytest`.

## Integration Points
- Listed-file consumers or companions: `sources/gcc/gcc/testsuite/gcc.dg/plugin/crash-test-nested-ice.c`.

## Risks
- The assertions are tightly coupled to serialized SARIF/HTML schema details and to helper-library accessors imported at runtime.

## Test/Build Signals
- Harness mode: `compile`.
