# Research: sources/gcc/gcc/analyzer/program-point.cc

## Purpose
`program-point.cc` implements the concrete behavior of `program_point`, the analyzer's notion of a location in the supergraph plus its interprocedural call-string context.

## Important APIs/data structures
- `program_point`: stores `supernode*` plus `call_string*`.
- `debug_diagnostic_context`: lightweight diagnostics context used only to print source lines with line numbers.
- Factory helpers: `program_point::origin` and `program_point::from_function_entry`.

## Control flow
- Printing flow:
  1. `print_source_line` renders the underlying source location if useful.
  2. `print` emits the call string and either `sn: <id>` plus optional source line or `origin`.
  3. `dump` writes the multiline representation to stderr.
- `to_json` serializes the supernode id and call string.
- `pop_from_call_stack` rewinds to the parent call string.
- `validate` checks call-string consistency against the current function in checking builds.
- `effectively_intraprocedural_p` first requires matching function and identical call-string object, then walks inlining metadata for both points to ensure the underlying inline history also matches.

## Dependencies
- GCC diagnostics/location support: `gcc-rich-location.h`, `diagnostics/event-id.h`.
- Analyzer graph context: `call-string.h`, `supergraph.h`, `region-model.h`, `program-state.h`, `exploded-graph.h`, `analysis-plan.h`, `inlining-iterator.h`.
- Selftest support.

## Integration points
- Used as part of exploded-node identity and hashing.
- Printed in logs, dumps, and potentially diagnostics/debugging tools.
- `effectively_intraprocedural_p` is a key helper for decisions that need to know whether two locations differ only by analyzer-internal inlining details.

## Risks
- Equality/hash are pointer-based for the call string, so correctness depends on call-string interning/canonicalization elsewhere.
- The stricter inline-history comparison in `effectively_intraprocedural_p` can be subtle; if inlining metadata changes, merge or path-comparison behavior may change too.

## Test/build signals
- Includes a local selftest verifying simple equality behavior.
- Validation logic is active only in checking builds, giving a low-overhead invariant check during development.
