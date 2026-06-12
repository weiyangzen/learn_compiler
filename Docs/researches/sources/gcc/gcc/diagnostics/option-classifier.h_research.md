# Research: sources/gcc/gcc/diagnostics/option-classifier.h

## Purpose
`option-classifier.h` declares the mutable diagnostic-classification stack used to implement command-line overrides and `#pragma GCC diagnostic push/pop` behavior.

## Important APIs/Data Structures
- `class option_classifier` exposes `init`, `fini`, `push`, `pop`, `classify_diagnostic`, `update_effective_level_from_pragmas`, `pch_save`, and `pch_restore`.
- `option_unspecified_p` and `get_current_override` are convenience queries over the current override array.
- The private `classification_change_t` struct models one history record.
- State members include `m_n_opts`, `m_classify_diagnostic`, `m_classification_history`, and `m_push_list`.

## Control Flow
Clients initialize the classifier with the total number of options, perform direct or location-based reclassifications, optionally save/restore state for PCH, and consult the classifier when deciding a diagnostic’s effective kind. Push/pop operations manipulate history rather than eagerly copying the whole override array.

## Dependencies
The header depends on `option-id.h`, `kinds.h`, and forward declarations for `context` and `diagnostic_info`.

## Integration Points
It bridges option identifiers, diagnostic kinds, pragma handling, and final emission logic in the diagnostics context. The `friend class context` declaration indicates tight coupling with higher-level diagnostic state management.

## Risks
- Consumers must call `init`/`fini` correctly; the class is not self-initializing.
- The header exposes just enough of the history model to reveal complexity without enforcing ordering or lifetime invariants itself.

## Test/Build Signals
The implementation in `option-classifier.cc` carries the runtime behavior; this header is validated indirectly by any diagnostic-classification and pragma tests in GCC. Successful builds confirm the private state layout still matches the implementation.
