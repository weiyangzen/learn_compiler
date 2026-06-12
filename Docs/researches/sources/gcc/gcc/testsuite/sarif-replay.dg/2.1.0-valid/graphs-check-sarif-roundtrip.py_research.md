# Research: sources/gcc/gcc/testsuite/sarif-replay.dg/2.1.0-valid/graphs-check-sarif-roundtrip.py

## Purpose
Checks SARIF graph structure, schema metadata, and selected node/edge fields.

## Important APIs/Data Structures
Primary helper modules include sarif, pytest. Top-level pytest entry points are test_basics, test_result_graph, test_run_graph. Important selectors/assertion helpers include sarif_from_env.

## Control Flow
An autouse fixture loads the replay artifact from the environment, after which one or more pytest functions navigate the decoded tree/object and assert exact fields, tags, IDs, or text fragments. The assertions are nested enough to validate both top-level graph presence and selected node/edge payloads.

## Dependencies
Depends on `pytest`. It also depends on the local `sarif` helper module for environment-driven SARIF loading and indexed result lookup.

## Integration Points
Integrates with the `sarif-replay.dg` replay harness by validating generated HTML or SARIF artifacts after they are exposed to pytest through environment-aware fixtures.

## Risks
The assertions are intentionally strict, so the main risks are exact message formatting drift, DOM/JSON structure drift, nested graph schema changes. This brittleness is useful because the files are golden-structure regressions rather than broad behavior tests.

## Test/Build Signals
Pytest success for test_basics, test_result_graph, test_run_graph is the build/test signal.
