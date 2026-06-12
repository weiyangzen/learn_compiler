# Research: sources/gcc/gcc/analyzer/call-summary.cc

## Purpose
This file implements function-call summaries and the machinery to replay a callee’s summarized state effects into a caller. It is a key performance feature for avoiding full re-analysis of already-analyzed callees.

## Important APIs/Data Structures
- `call_summary`
  - `get_state`
  - `get_fndecl`
  - `get_desc`
  - `dump_to_pp`
- `call_summary_replay`
  - constructor that seeds parameter/varargs mappings
  - `convert_svalue_from_summary`
  - `convert_region_from_summary`
  - `convert_key_from_summary`
  - mapping caches for summary-to-caller `svalue` and `region`
- Supports many `svalue` kinds (`SK_INITIAL`, `SK_BINOP`, `SK_COMPOUND`, `SK_CONST_FN_RESULT`, etc.) and many `region` kinds (`RK_DECL`, `RK_FIELD`, `RK_ELEMENT`, `RK_HEAP_ALLOCATED`, etc.).

## Control Flow
- `call_summary::get_desc` builds a user-facing description. If multiple summaries exist for one function, it tries to distinguish them by return value, including special wording for `NULL` and heap-allocated pointers.
- `call_summary_replay` constructor builds the initial mapping from callee parameter initial values and varargs regions to caller argument `svalue`s.
- `convert_svalue_from_summary` and `convert_region_from_summary` memoize conversions and recursively rebuild summary-side symbolic structures in caller context.
- Replay logic reuses global/function/string regions directly when safe, maps result decls to the caller LHS, ignores purely local callee state when it should not escape, and synthesizes fresh heap regions for callee-allocated heap state.

## Dependencies
- `region_model`, `region_model_manager`, `store_manager`, `exploded_graph`, and per-function summary storage.
- GCC tree/type compatibility checks.
- The analyzer’s `svalue` and `region` class hierarchies.

## Integration Points
- Used when the analyzer decides to approximate a callee by replaying a stored summary instead of stepping into the function.
- Depends on `call_details` for caller-side argument and LHS access.
- Works closely with per-function analyzer data, exploded nodes, and the region/store managers.

## Risks
- Replay is intentionally lossy for some region kinds such as locals, `alloca`, and varargs metadata; that preserves caller relevance but can miss effects.
- The conversion switch is wide and tightly coupled to the current `svalue`/`region` taxonomies; adding new kinds requires updating replay logic.
- Returning `nullptr` for unsupported conversions can silently limit summary applicability.

## Test/Build Signals
- Analyzer-only compilation via `ENABLE_ANALYZER`.
- Dump methods expose the summary, caller state, and mapping tables, which is a strong debugging aid when replay precision regresses.
- Multi-summary description heuristics make differing return behaviors observable in verbose edges.
