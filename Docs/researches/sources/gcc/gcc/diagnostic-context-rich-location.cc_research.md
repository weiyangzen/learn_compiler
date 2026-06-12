# Research: sources/gcc/gcc/diagnostic-context-rich-location.cc

## Purpose
`diagnostic-context-rich-location.cc` implements lazy construction of diagnostic context paths for GIMPLE-based warnings. Instead of eagerly building a path, it reconstructs a short explanation trail from dominator relationships only when the diagnostic actually needs contextual path output.

## Important APIs/data structures
- `lazy_diagnostic_context_path::make_inner_path()`: the only implementation in the file and the core behavior of the feature.
- `diagnostics::paths::path` and `simple_diagnostic_path`: the produced path object.
- `tree_logical_location_manager`: passed into the path so logical/source locations can be rendered coherently.
- GIMPLE/CFG entities: `gimple`, `basic_block`, `gimple_stmt_iterator`, `edge`, and dominator helpers.
- Global/context state used directly:
  - `global_dc->get_reference_printer()`
  - `flag_diagnostics_show_context`
  - `cfun`

## Control flow
- `make_inner_path` first creates an empty `simple_diagnostic_path`.
- It exits early when context display is disabled or when there is no associated statement/basic block.
- Starting from the warning statement's basic block, it walks up the immediate-dominator chain.
- For each step, it only considers blocks with a single predecessor, using that predecessor edge to infer which branch was taken.
- It inspects the terminator of the predecessor block and currently only records events for `GIMPLE_COND`.
- Each discovered condition adds a path event describing whether the condition evaluated to true or false.
- The walk stops at the entry block or when the configured context depth limit is reached.
- If any contextual events were recorded, it appends a final event at the warning location stating that the warning happens there.

## Dependencies
- Depends on GIMPLE, CFG, and dominator APIs from the included GCC middle-end headers.
- Depends on the lazy-path abstraction declared in `diagnostic-context-rich-location.h`.
- Uses the global diagnostics context and diagnostics flags indirectly via `global_dc` and `flag_diagnostics_show_context`.

## Integration points
- This file is the operational backend for `lazy_diagnostic_context_path`, which is embedded by `rich_location_with_details` in the paired header.
- It integrates diagnostics with GIMPLE CFG structure, so warning emitters can attach richer locations without immediately paying path-construction cost.
- The use of `simple_diagnostic_path` and `global_dc->get_reference_printer()` ties it into the general diagnostics path-rendering pipeline.

## Risks
- The heuristic is intentionally limited: it only handles `GIMPLE_COND`, only follows single-predecessor steps, and may miss relevant context for switches or more complex CFG patterns.
- It depends on dominator information already being available for `cfun`; otherwise it silently degrades to an empty path.
- The edge interpretation assumes `EDGE_TRUE_VALUE` is enough to distinguish taken branches; unusual terminators may need more nuanced handling.
- Because it suppresses events lacking source locations, some semantically useful context can disappear from user-visible output.

## Test/build signals
- The file is small and has no local assertions or selftests; validation signal is behavioral, through emitted diagnostics that show context paths when enabled.
- Comments explicitly document the intended CFG heuristic and a future extension point for `GIMPLE_SWITCH`, which serves as design guidance for future maintenance.
