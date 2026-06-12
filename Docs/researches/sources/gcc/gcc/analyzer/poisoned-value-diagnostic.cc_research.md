# Research: sources/gcc/gcc/analyzer/poisoned-value-diagnostic.cc

## Purpose
`poisoned-value-diagnostic.cc` defines the concrete deferred diagnostic used for uses of poisoned values: uninitialized values, use-after-free/delete, and stale stack-frame pointers.

## Important APIs/data structures
- `poisoned_value_diagnostic`: subclass of `pending_diagnostic_subclass`.
- Core fields:
  - `m_expr`: expression shown to the user,
  - `m_pkind`: `poison_kind`,
  - `m_src_region`: source region for interesting-region tracking,
  - `m_check_expr`: expression used during feasible-path validation.
- Publicly exposed factory: `make_poisoned_value_diagnostic`.

## Control flow
- `get_controlling_option` maps poison kinds to the specific analyzer warning option.
- `terminate_path_p` always returns true, so the warning point is treated as path-ending.
- `emit` selects the warning text and CWE metadata based on poison kind.
- `describe_final_event` specializes the final path event text so the path ends with the same poison-specific wording as the main warning.
- `mark_interesting_stuff` records source-region creation and reads when a source region is known.
- `check_valid_fpath_p` suppresses false positives by re-checking the feasible-path value of `m_check_expr`; if the feasible graph no longer sees the same poison kind, the diagnostic is rejected.
- `maybe_add_sarif_properties` emits debug-oriented analyzer-specific SARIF properties.

## Dependencies
- Depends on `region-model.h` for region and poisoned-svalue queries.
- Uses the feasible-graph API for path validation and SARIF support for result properties.
- Inherits all base contracts from `pending_diagnostic`.

## Integration points
- Intended to be created by region-model or checker logic when poisoned values are consumed.
- Uses the generic pending-diagnostic pipeline for path construction, but overrides the key pieces needed for poison-specific messages and false-positive suppression.
- SARIF property emission makes this diagnostic easier to inspect in machine-readable outputs.

## Risks
- Equality ignores `m_check_expr`, so deduplication is keyed to the visible expression, poison kind, and source region rather than the exact feasibility probe.
- Feasible-path suppression depends on being able to re-evaluate `m_check_expr`; if that expression is unavailable, the diagnostic falls back to trusting the original path.
- CWE tagging is present for uninitialized and use-after-free cases but still incomplete for stale-stack diagnostics.

## Test/build signals
- Built only under `ENABLE_ANALYZER`.
- No local selftests in this file.
- The explicit false-positive suppression logic is a strong signal that this diagnostic has seen real merge/feasibility drift in practice.
