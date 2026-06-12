# Research: sources/gcc/gcc/simple-diagnostic-path.cc

## Purpose
This file implements concrete diagnostic-path classes backed by GCC `tree` objects and a formatted text printer. It provides a lightweight path/event/thread model for diagnostics and contains a small selftest validating intraprocedural path behavior.

## Important APIs/data structures
- `simple_diagnostic_path`: vector-backed implementation of `diagnostics::paths::path`.
- `simple_diagnostic_event`: event object storing `location_t`, `fndecl`, stack depth, formatted description, connectivity flag, and thread id.
- `simple_diagnostic_thread`: named thread implementation.
- Core methods: constructor, `get_event`, `get_thread`, `same_function_p`, `add_thread`, `add_event`, `add_thread_event`, `connect_to_next_event`.
- Selftest entry point: `selftest::simple_diagnostic_path_cc_tests()`.

## Control flow
- Path construction seeds a default `"main"` thread.
- `add_event` and `add_thread_event` clear the shared pretty-printer buffer, format a localized message through `text_info`, instantiate a new `simple_diagnostic_event`, push it into `m_events`, and clear the buffer again.
- `connect_to_next_event` marks the most recently added event so renderers can visually join it to the next event.
- The embedded selftest builds a dummy function declaration, adds two events, and checks event count, thread count, intraprocedural classification, and quote-normalized descriptions.

## Dependencies
- Uses GCC diagnostic infrastructure: `diagnostic.h`, `diagnostics::paths`, `pretty_printer`, `rich_location`, and `label_text`.
- Depends on tree/logical-location support via `tree_logical_location_manager`.
- Uses i18n/localization support through `_()` and test stabilization through `auto_fix_quotes` from `selftest.h`.

## Integration points
- Intended as a concrete path container for diagnostics that want a simple in-memory event sequence without a more specialized graph/path object.
- Event logical locations are derived from `fndecl`, linking path rendering to function-level location reporting.
- Selftests integrate with the generic GCC selftest harness via `simple_diagnostic_path_cc_tests`.

## Risks
- Formatted event text is stored as an allocated string snapshot; incorrect pretty-printer reuse or localization assumptions could produce stale or inconsistent text.
- `add_thread_event` always localizes format strings, while `add_event` can disable localization; callers need to choose the right entry point for stable test output.
- Thread ids are vector indices with no extra validation, so misuse by callers could index the wrong thread.

## Test/build signals
- Contains a built-in `CHECKING_P` selftest.
- The selftest explicitly disables color and normalizes quotes, which signals prior sensitivity to global printer state and locale-dependent output.
