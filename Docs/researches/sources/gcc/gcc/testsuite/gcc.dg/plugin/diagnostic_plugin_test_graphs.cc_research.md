# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_graphs.cc

## Purpose
- Exercises diagnostic graph emission for both per-result metadata and run-level global graphs.
- It is synthetic by design and only reacts to a marker call.

## Important APIs/Data Structures
- Important types are `pass_test_graph_emission`, `lazy_passes_graph`, `diagnostics::metadata::lazy_digraphs`, and `diagnostics::digraphs::{digraph,node,edge}`.
- `report_diag_with_graphs` constructs two result graphs and `plugin_init` reports a global pass-manager graph.

## Control Flow
- `plugin_init` registers a GIMPLE pass after `ssa` and also calls `global_dc->report_global_digraph`.
- When the pass sees `here()`, it emits one error at that location with two lazily created digraphs attached as metadata.

## Dependencies
- Depends on GIMPLE scanning, rich locations, diagnostic metadata, digraph support, and the pass-manager interface.
- HTML and SARIF tests also depend on downstream formatters preserving graph structure.

## Integration Points
- Producer for `diagnostic-test-graphs*.c` and the two graph validator scripts.
- The run-level graph is only fully checked by the HTML and SARIF validators.

## Risks
- Pass numbering and pass-list layout can vary as GCC evolves, making the run graph especially brittle.
- Hard-coded node ids and labels propagate directly into the validators.

## Test/Build Signals
- Registered as a GIMPLE pass after `ssa` and guarded by `plugin_default_version_check`.
- Expected output is one placeholder error with graphs plus one run-level `Optimization Passes` graph.
