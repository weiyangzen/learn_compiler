# Research: sources/gcc/gcc/analyzer/pending-diagnostic.h

## Purpose
`pending-diagnostic.h` declares the deferred-diagnostic abstraction used by the analyzer. It defines how warnings are represented before emission, how they compare for deduplication, how they customize path wording, and how supplemental notes are represented.

## Important APIs/data structures
- `interesting_t`: region-creation and region-read annotations used to enrich paths.
- `evdesc::*` structs: typed payloads for wording callbacks, including `state_change`, `origin_of_state`, `call_with_state`, `return_of_state`, `copy_of_state`, `use_of_state`, and `final_event`.
- `diagnostic_emission_context`: emission facade around `saved_diagnostic`, `rich_location`, metadata, and logger.
- `pending_diagnostic`: core polymorphic interface with:
  - emission (`emit`),
  - dedup/equality (`get_kind`, `subclass_equal_p`, `equal_p`),
  - warning option selection,
  - path termination policy,
  - wording hooks for state/path events,
  - custom checker-path event hooks,
  - supersession and feasibility hooks,
  - SARIF-property extension.
- CRTP helpers: `pending_diagnostic_subclass<T>` and analogous `pending_note_subclass<T>`.
- `pending_note`: deferred supplemental note abstraction.

## Control flow
- Diagnostics are created as subclass instances and retained until the analyzer decides whether to emit or reject them.
- Early rejection can happen via `get_controlling_option` and `check_valid_fpath_p`; final emission happens via `emit`.
- During path materialization, the diagnostic manager consults optional wording hooks and event-insertion hooks to refine the checker path around the generic events.
- `supercedes_p` allows one diagnostic at a statement to suppress another.
- `mark_interesting_stuff` lets subclasses nominate regions that should trigger creation/value-origin events elsewhere in the pipeline.

## Dependencies
- Depends on diagnostic metadata support and analyzer state-machine/state-transition headers.
- Uses analyzer and GCC types such as `tree`, `state_machine::state_t`, `warning_event`, `checker_path`, `exploded_edge`, `feasible_node`, and SARIF objects via forward use.

## Integration points
- Concrete analyzer warnings derive from `pending_diagnostic`, including the poisoned-value implementation in the listed sources.
- Diagnostic path rendering, SARIF generation, feasibility validation, and deduplication all hinge on this interface.
- `pending_note` gives diagnostics a parallel channel for extra notes without folding them into the main warning abstraction.

## Risks
- The interface mixes emission, deduplication, feasibility, path construction, and wording, so subclass authors must implement a coherent subset or risk inconsistent diagnostics.
- Hand-coded kind strings are part of equality dispatch; collisions or mismatches would break dedup behavior.
- Many hooks default to no-op, which is safe but can leave diagnostics technically correct yet hard to understand if subclasses omit richer wording.

## Test/build signals
- Declarative header only; behavior is exercised through implementations and the analyzer's diagnostic tests.
- The CRTP helpers reduce subclass boilerplate and lower the risk of equality bugs compared with fully manual implementations.
