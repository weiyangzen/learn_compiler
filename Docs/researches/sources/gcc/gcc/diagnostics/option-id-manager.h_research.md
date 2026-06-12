# Research: sources/gcc/gcc/diagnostics/option-id-manager.h

## Purpose
`option-id-manager.h` defines the abstract client hook through which the diagnostics subsystem asks front ends or embedding environments about option state, user-facing option names, and documentation URLs.

## Important APIs/Data Structures
- `class option_id_manager` declares three pure virtual methods:
  - `option_enabled_p(option_id)` returns `1`, `0`, or `-1`.
  - `get_option_name(option_id, orig_diag_kind, diag_kind)` returns a printable label for the controlling option.
  - `get_option_url(option_id)` returns an optional documentation URL.
- The interface uses `option_id`, `label_text`, and `diagnostics::kind` but does not own those types.

## Control Flow
Diagnostics contexts call `option_enabled_p` while computing classification baselines, and sinks call `get_option_name`/`get_option_url` when they want to append option provenance such as `[-Wfoo]` or a hyperlink. The interface also reserves `option_id(0)` as a special always-warn/global case.

## Dependencies
The header depends on the existence of `option_id`, `label_text`, and `diagnostics::kind` declarations via surrounding includes in translation units.

## Integration Points
This is a key seam between generic diagnostics code and compiler-specific option handling. `option-classifier`, HTML output, text output, and lazy-path suppression tests all rely on implementations of this interface.

## Risks
- The ternary `option_enabled_p` contract is subtle; `-1` means “not a simple on/off switch” rather than hard failure.
- Returning borrowed or temporary data through `label_text` incorrectly would immediately affect sink rendering.
- The special meaning of option 0 has to stay consistent across clients.

## Test/Build Signals
There are no direct tests in the header, but selftests such as the all-warnings-disabled stub in `lazy-paths.cc` exercise the interface. Build success depends on client implementations matching the declared virtual signatures.
