# Research: sources/gcc/gcc/diagnostics/option-classifier.cc

## Purpose
`option-classifier.cc` implements mutable diagnostic classification state, including command-line overrides, pragma push/pop history, and PCH serialization for that history. It is the runtime engine behind changing a diagnostic from warning to error/ignored/etc. based on option state and source-location-sensitive pragmas.

## Important APIs/Data Structures
- `option_classifier::init`/`fini` manage the override array and history vectors.
- `classification_change_t` records `(location, option, kind)` for each pragma-driven change.
- `m_classify_diagnostic` stores the current per-option override array.
- `m_classification_history` stores location-ordered changes, including synthetic `kind::pop` entries.
- `m_push_list` stores indices into the history vector for pragma push/pop matching.
- `pch_save` and `pch_restore` serialize/deserialize history for precompiled headers.

## Control Flow
`init` allocates `m_classify_diagnostic` and fills it with `kind::unspecified`. Non-location-based classification changes update the array directly. Location-based changes, used for pragmas, first snapshot the command-line baseline if the option had not yet been materialized, then scan backward through history to determine the previous effective kind, and finally append a new `classification_change_t`. `push` records the current history length; `pop` appends a `kind::pop` marker whose `option` field stores the history index to jump back to.

When a diagnostic is about to emit, `update_effective_level_from_pragmas` walks each inline-location associated with the diagnostic and searches the history backward for the nearest earlier applicable change. It respects `kind::pop` by rewinding the search index and applies either the matching option-specific override or the global option-0 override. PCH save/restore persists only the history and push stack, assuming the base override array is reconstructed elsewhere.

## Dependencies
- Core diagnostics declarations from `diagnostic.h` and `version.h`.
- GCC vector/allocation helpers and line-map ordering checks.
- The `diagnostics::context` interface for checking current option enabled state.

## Integration Points
This file sits between command-line option management, pragma parsing, and final diagnostic emission. It consumes `option_id`, `diagnostics::kind`, and `diagnostic_info`, and it is consulted to update `diagnostic_info::m_kind` just before sinks see the diagnostic.

## Risks
- The pragma history search is explicitly noted as a linear reverse scan, so very large pragma histories may hurt performance.
- `kind::pop` reuses the `option` field to store a history index, which is compact but easy to misunderstand.
- Correctness depends on history remaining in source-location order.
- PCH restore assumes empty history/push vectors and does not rebuild the current override array from file data alone.

## Test/Build Signals
This file has no local selftests in the subset, so confidence comes from broader diagnostics/pragma behavior and successful PCH round trips. Build compatibility depends on `diagnostic_info` and line-map APIs retaining the fields and semantics used here.
