# Research: sources/gcc/gcc/testsuite/sarif-replay.dg/2.1.0-valid/embedded-links-check-html.py

## Purpose
Checks that embedded links in replayed diagnostics become the expected HTML anchor structure.

## Important APIs/Data Structures
Primary helper modules include htmltest, pytest. Top-level pytest entry points are test_generated_html. Important selectors/assertion helpers include html_tree_from_env, make_tag, get_diag_by_index, get_message_within_diag, assert_tag.

## Control Flow
An autouse fixture loads the replay artifact from the environment, after which one or more pytest functions navigate the decoded tree/object and assert exact fields, tags, IDs, or text fragments.

## Dependencies
Depends on `pytest`. It also depends on the local `htmltest` helper module and namespace utilities for XHTML traversal.

## Integration Points
Integrates with the `sarif-replay.dg` replay harness by validating generated HTML or SARIF artifacts after they are exposed to pytest through environment-aware fixtures.

## Risks
The assertions are intentionally strict, so the main risks are exact message formatting drift, DOM/JSON structure drift. This brittleness is useful because the files are golden-structure regressions rather than broad behavior tests.

## Test/Build Signals
Pytest success for test_generated_html is the build/test signal.
