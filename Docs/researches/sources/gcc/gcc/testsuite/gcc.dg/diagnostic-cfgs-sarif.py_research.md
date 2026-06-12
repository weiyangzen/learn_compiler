# Research: sources/gcc/gcc/testsuite/gcc.dg/diagnostic-cfgs-sarif.py

## Purpose
This file is a GCC `gcc.dg` regression test for diagnostic formatting and source-location reporting. The file acts as a post-processing validator for diagnostic output serialized as HTML or SARIF.

## Important APIs/Data Structures
- Pytest function `sarif()` checks structured diagnostic output.
- Pytest function `get_graph_by_description()` checks structured diagnostic output.
- Pytest function `test_graphs()` checks structured diagnostic output.
- Pytest function `test_ssa()` checks structured diagnostic output.
- Pytest function `test_expand()` checks structured diagnostic output.
- Python module `sarif` provides parsing helpers or test infrastructure.

## Control Flow
Pytest autouse fixtures load structured output from environment variables before assertions run. Test functions traverse parsed output objects and assert required tags, fields, or result counts.

## Dependencies
- Runtime dependency on Python helper module `sarif`.
- Runtime dependency on Python helper module `pytest`.
- Requires `pytest` plus the GCC testsuite helper modules loaded from the test environment.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.
- The script consumes environment-provided report artifacts rather than compiling code directly, so it sits after the compiler invocation step.

## Risks
- The validator assumes a specific schema shape for emitted HTML/SARIF, so format evolution requires synchronized test updates.

## Test/Build Signals
- No explicit `dg-*` directives are present in the file body; the signal comes from the source shape itself.
- The script itself is a test oracle: passing means the parsed report object satisfies all assertions.
