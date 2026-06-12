# Research: sources/gcc/gcc/testsuite/lib/sarif.py

## Purpose
Provides lightweight JSON accessors for GCC SARIF tests. It turns generated `.sarif` files into Python objects and hides repeated dictionary paths for common assertions.

## Important APIs/Data Structures
`sarif_from_env()` reads `SARIF_PATH`, appends `.sarif`, and returns parsed JSON. Accessor helpers expose nested SARIF structure: `get_location_artifact_uri`, `get_location_physical_region`, `get_location_snippet_text`, `get_location_relationships`, and `get_result_by_index`. Path-diagnostics helpers `get_state_graph`, `get_state_node_attr`, `get_state_node_kind`, `get_state_node_name`, `get_state_node_type`, and `get_state_node_value` reach into GCC-specific extension properties such as `gcc/diagnostics/paths/event/state_graph`.

## Control Flow
Tests typically build a fixture around `sarif_from_env()`, then select the first run and a target result, then assert field values with either direct indexing or these helpers. The module is intentionally stateless and synchronous.

## Dependencies
Uses only the Python standard library: `json` and `os`.

## Integration Points
Imported by multiple pytest files in `libgdiagnostics.dg`. The helper assumes GCC’s SARIF sink emits a single-run file and uses GCC-specific `properties` keys for state-graph metadata.

## Risks
Most helpers assume required keys exist and will raise `KeyError` or `IndexError` on malformed or version-shifted SARIF. `get_result_by_index` hardcodes `runs[0]`, which is fine for these tests but not generic SARIF handling.

## Test/Build Signals
If this module can parse the emitted file and the helper lookups succeed, downstream pytest failures are more likely semantic mismatches than decode issues. Breakage here usually means missing `SARIF_PATH`, invalid JSON, or a changed GCC SARIF shape.
