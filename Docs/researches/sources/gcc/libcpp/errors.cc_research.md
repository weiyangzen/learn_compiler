# Research: sources/gcc/libcpp/errors.cc

## Purpose

This file is the diagnostic adapter layer for `libcpp`. It converts internal preprocessor state into location-aware warnings, pedantic warnings, notes, and errors, then forwards them through the callback installed in `cpp_reader`. It also provides a scoped mechanism to temporarily suppress diagnostics.

## Important APIs/Data Structures

- Location helpers:
  - `cpp_diagnostic_get_current_location`
  - `cpp_get_diagnostic_override_loc`
- Core forwarding helpers:
  - `cpp_diagnostic_at`
  - `cpp_diagnostic`
  - `cpp_diagnostic_with_line`
- Public diagnostic wrappers:
  - `cpp_error`
  - `cpp_warning`
  - `cpp_pedwarning`
  - `cpp_warning_syshdr`
  - `cpp_warning_at`
  - `cpp_pedwarning_at`
  - `cpp_error_with_line`
  - `cpp_warning_with_line`
  - `cpp_pedwarning_with_line`
  - `cpp_warning_with_line_syshdr`
  - `cpp_error_at` overloads for `location_t` and `rich_location *`
  - `cpp_errno`
  - `cpp_errno_filename`
- RAII suppression utility:
  - `cpp_auto_suppress_diagnostics`

Important data carried through these APIs includes `cpp_reader`, `cpp_diagnostic_level`, `cpp_warning_reason`, `location_t`, `rich_location`, and the callback slot `pfile->cb.diagnostic`.

## Control Flow

There are three main paths:

1. Current-token diagnostics:
   - wrapper such as `cpp_warning` or `cpp_error` is called
   - `cpp_diagnostic` asks `cpp_diagnostic_get_current_location` for the best current source location
   - `cpp_diagnostic_at` forwards to the callback
2. Explicit-location diagnostics:
   - wrapper such as `cpp_warning_with_line` or `cpp_error_at` is called
   - `cpp_diagnostic_with_line` or `cpp_diagnostic_at` builds a `rich_location`
   - optional column override is applied
   - callback receives the translated message and location
3. Error-with-`errno` diagnostics:
   - `cpp_errno` or `cpp_errno_filename` formats the strerror text and delegates to the same location-aware machinery

Two location policies matter throughout:

- In traditional mode, `cpp_diagnostic_get_current_location` prefers directive-line or highest-line bookkeeping instead of previous-token locations.
- If `pfile->diagnostic_override_loc` is set and the level is not `CPP_DL_NOTE`, the override location replaces the nominal location before the callback sees the diagnostic.

`cpp_auto_suppress_diagnostics` temporarily replaces `pfile->cb.diagnostic` with a lambda that always returns `true`, then restores the original callback in its destructor.

## Dependencies

- `cpp_reader` state from `cpplib.h` / `internal.h`, especially:
  - `state.in_directive`
  - `directive_line`
  - `line_table`
  - `cur_token`
  - `cur_run`
  - `diagnostic_override_loc`
  - callback table `cb`
- GCC location infrastructure via `rich_location`.
- Localization and runtime support via `_()` and `xstrerror(errno)`.

## Integration Points

- Every part of `libcpp` that emits a diagnostic relies on this file, either directly through public wrappers or indirectly through helper layers in other translation units.
- Front ends provide the actual presentation behavior by supplying `pfile->cb.diagnostic`; this file deliberately does not own rendering, formatting policy, or emission destinations.
- Override locations let higher-level constructs such as synthetic tokens or `_Pragma` expansions attribute diagnostics to user-facing locations instead of internal buffer positions.
- The suppression helper is used when `libcpp` wants best-effort parsing or validation without surfacing errors to the user.

## Risks

- `pfile->cb.diagnostic` is mandatory; missing it triggers `abort()`. Initialization order therefore matters.
- Incorrect current-token bookkeeping can shift diagnostics backward or to location zero, especially around token-run boundaries.
- Override-location behavior intentionally skips notes; if callers assume notes will follow the same remapping, diagnostic grouping can look inconsistent.
- The suppression helper rewrites a shared callback field on `cpp_reader`; misuse across overlapping scopes or re-entrant flows would be hazardous.

## Test/Build Signals

- Strong behavioral signal: diagnostics are only functional if a callback is installed and can accept `rich_location` objects.
- Distinct code paths worth testing:
  - traditional vs non-traditional location selection
  - override location precedence
  - explicit column overrides
  - system-header warning path via `CPP_DL_WARNING_SYSHDR`
  - `errno` formatting, including the special `"" -> "stdout"` case in `cpp_errno_filename`
- Build signal: this file uses C++ features such as constructor/destructor definitions and a lambda in `cpp_auto_suppress_diagnostics`, so it depends on the C++ compiler checks configured for `libcpp`.
