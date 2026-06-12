# Research: sources/gcc/gcc/analyzer/analyzer-logging.cc

## Purpose
This file implements the analyzer's lightweight hierarchical logging facility. It provides structured indentation, pretty-printer based formatting, refcounted lifetime management, and automatic flushing for crash-friendly traces.

## Important APIs/Data Structures
- `logger`: owns a `pretty_printer`, indentation state, output `FILE *`, and manual refcount.
- `log_user`: helper that tracks a possibly-null `logger *` and maintains refcounts.
- Key methods:
  - `log`, `log_va`, `log_partial`, `log_va_partial`
  - `start_log_line`, `end_log_line`
  - `enter_scope`, `exit_scope`
  - `incref`, `decref`

## Control Flow
- The `logger` constructor clones a reference pretty-printer, disables color, switches `%qE` formatting to `default_tree_printer`, and emits the GCC version banner.
- `log_va` wraps one full line: start indentation, format, newline, flush.
- `enter_scope` logs an entering line then increments indentation; `exit_scope` decrements and logs an exit line.
- Lifetime is manual: clients `incref` on acquisition and `decref` on release, and `decref` deletes the logger at refcount zero.
- `log_user::set_logger` safely swaps ownership between old and new loggers.

## Dependencies
- GCC pretty-printing and diagnostics infrastructure.
- `print_version` from GCC to stamp logs.
- `default_tree_printer` to preserve SSA-name-centric formatting important to analyzer debugging.

## Integration Points
- Used throughout the analyzer via `log_user`, `log_scope`, and macro wrappers from the header.
- `analyzer-language.cc` builds a temporary logger for TU-finished work.
- Any analyzer subsystem can attach to a shared logfile while avoiding use-after-free through explicit refcounting.

## Risks
- Manual refcounting is correct but brittle compared with RAII ownership; misuse can leak or double-delete.
- `logger::~logger` logs during destruction, so caller code must preserve valid output state until the last decref.
- `exit_scope` tolerates indentation mismatch by logging a warning instead of asserting, which can hide structural misuse in production logs.

## Test/Build Signals
- Compiled only with `ENABLE_ANALYZER`.
- Automatic line flushing means logs are a strong runtime signal when diagnosing crashes or path-exploration hangs.
- The constructor’s version banner and nested `entering:`/`exiting:` lines make smoke testing straightforward.
