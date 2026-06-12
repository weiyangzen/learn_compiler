# Research: sources/gcc/gcc/analyzer/state-transition.cc

## Purpose
`state-transition.cc` implements lightweight path-event objects that describe how analyzer state moved from one region/expression to another. These transitions are used to enrich diagnostic paths with origins, copies, uses, call boundaries, and return boundaries.

## Important APIs/Data Structures
- Base class `state_transition` provides `dump`, `make`, and `get_src_event_id`.
- Concrete subclasses are `state_transition_origin`, `state_transition_at_call`, `state_transition_at_return`, `state_transition_copy`, and `state_transition_use`.
- Each subclass implements `clone`, `dump_to_pp`, and `get_kind`, with call/return variants also exposing dynamic-cast helpers declared in the header.
- `state_transition::m_prev_state_transition` and `m_event_id` link transitions into a path-like chain.

## Control Flow
- `state_transition::make` is the main factory:
  - if there is no source region, it creates an `origin` transition for the destination expression;
  - if source and destination are SSA names of the same underlying variable under the same parent region, it suppresses the transition to avoid noisy self-copy messages;
  - if the source expression is printable and the destination is printable, it creates a `copy`;
  - if only the source is printable, it creates a `use`;
  - otherwise it returns `nullptr`.
- `get_src_event_id` walks one link backward through `m_prev_state_transition` to retrieve the predecessor event id for path narration.
- Each subclass’s `dump_to_pp` encodes a concise textual representation used by debug dumps.

## Dependencies
- Uses GCC tree/GIMPLE pretty-print support, callsite-expression formatting, and analyzer graph/path headers.
- Depends on `printable_expr_p`, `region` APIs, SSA inspection macros, and analyzer callsite wrappers.

## Integration Points
- The file is a support layer for diagnostic path construction rather than a checker in its own right.
- `state_transition_at_call` and `state_transition_at_return` connect abstract state movement to interprocedural call boundaries.
- The returned objects are designed to be chained and annotated with event ids by higher-level path-building code.

## Risks
- The suppression heuristic for same-variable SSA copies reduces noise, but if too aggressive it can hide meaningful rebindings.
- `make` returns `nullptr` for non-printable expressions, so path quality depends on how often the surrounding analyzer can synthesize printable trees.
- These transitions carry presentation-oriented data; if expression canonicalization changes, path wording may shift without any checker logic changing.

## Test/Build Signals
- Built only with `ENABLE_ANALYZER`.
- Includes a dedicated `dump()` debug helper, indicating direct inspection during analyzer development.
- The narrow implementation and explicit pretty-print strings make this file a likely target for path-format regression tests even though no local selftests were shown.
