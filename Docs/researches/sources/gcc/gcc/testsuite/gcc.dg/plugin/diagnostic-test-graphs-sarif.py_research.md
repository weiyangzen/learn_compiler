# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic-test-graphs-sarif.py

## Purpose
- Validates SARIF graph serialization for the graph-emission plugin.
- Checks both the result payload and the run-level graph list.

## Important APIs/Data Structures
- Defines a `sarif` fixture plus `test_basics`, `test_result_graph`, and `test_run_graph`.
- Important structures are `runs[0]["results"]`, `result["graphs"]`, and `run["graphs"]`.

## Control Flow
- The validator parses the SARIF file, checks schema and version, then asserts one error result with two attached graphs and one run graph.
- It also checks custom graph properties like `/placeholder-prefix/color`, proving that arbitrary metadata survives JSON export.

## Dependencies
- Depends on `pytest`, the testsuite SARIF helper module, and the SARIF artifact from `diagnostic-test-graphs-sarif.c`.
- Assumes the current graph-to-SARIF mapping shape used by GCC.

## Integration Points
- Consumes output from `diagnostic_plugin_test_graphs.cc` and indirectly validates the plugin-init call that reports the global pass graph.
- Pairs with the C harness `diagnostic-test-graphs-sarif.c`.

## Risks
- Ordering is asserted directly, so benign reordering can fail the test.
- The pass-manager graph is only sampled, not exhaustively validated.

## Test/Build Signals
- Run after `verify-sarif-file` via `run-sarif-pytest`.
- Success requires schema `2.1.0`, one error result, two result graphs, and a run graph headed `Optimization Passes`.
