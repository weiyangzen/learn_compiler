# Research: sources/gcc/gcc/analyzer/state-transition.h

## Purpose
`state-transition.h` declares the diagnostic-path transition objects used to record how tracked state originated, crossed calls, returned from calls, was copied, or was merely used. It is a path-description API for analyzer diagnostics.

## Important APIs/Data Structures
- `state_transition` is the abstract base with `clone`, `dump_to_pp`, `get_kind`, `make`, `dump`, and `get_src_event_id`.
- `state_transition::kind` enumerates `origin`, `at_call`, `at_return`, `copy`, and `use`.
- `state_transition_origin` stores `m_dst_reg_expr`.
- `state_transition_at_call` stores a `callsite_expr`.
- `state_transition_at_return` is a marker transition with no payload.
- `state_transition_copy` stores both source and destination expressions and asserts they are printable.
- `state_transition_use` stores a source expression for non-copy consumption.
- The base class also stores `m_prev_state_transition` and `m_event_id` for chaining into a diagnostic path.

## Control Flow
- Higher-level analyzer code constructs transitions via `state_transition::make` or directly via concrete subclasses.
- Consumers can clone transitions when duplicating path state, print them for debugging, inspect their `kind`, or use the specialized dyn-cast hooks for call/return transitions.
- The header is designed around immutable transition snapshots linked by explicit predecessor pointers.

## Dependencies
- Depends on analyzer `callsite-expr.h`, diagnostic event-id support, `region`, `tree`, and pretty-printer infrastructure from the broader analyzer/GCC codebase.

## Integration Points
- Used by checker-path and diagnostic emission code to narrate value flow across regions and calls.
- The call-specific subclasses align with interprocedural reporting, while copy/use/origin cover intra-procedural state provenance.

## Risks
- The API assumes event chaining and ownership are managed correctly by higher layers; the header itself does not enforce smart-pointer linkage for `m_prev_state_transition`.
- Because the classes mix analysis provenance with printable trees, misuse by callers could produce invalid or unhelpful diagnostic paths.

## Test/Build Signals
- Header is part of analyzer-only infrastructure.
- Constructor assertions in `state_transition_copy` and the explicit dyn-cast helpers indicate the design expects internal invariant checking in debug builds.
- The small, focused type hierarchy suggests path-format tests and debug dumps are the primary verification mechanisms.
