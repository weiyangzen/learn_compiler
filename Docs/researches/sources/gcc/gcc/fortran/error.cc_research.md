# Research: sources/gcc/gcc/fortran/error.cc

## Purpose

`error.cc` implements GNU Fortran front-end diagnostics. It adapts GCC's shared diagnostic machinery to Fortran source locations, `%C` and `%L` format specifiers, buffered parser errors, standard-conformance notifications, warning/error suppression, and Fortran-specific output style. It also provides helpers for wide-character printing used by diagnostics and parse-tree dumps.

## Important APIs and Data Structures

- `gfc_error_buffer` wraps a diagnostic buffer plus a `flag` that records whether an error occurred.
- File-level state includes `suppress_errors`, `warnings_not_errors`, `buffered_p`, `error_buffer`, `pp_error_buffer`, `pp_warning_buffer`, and `curr_diagnostic`.
- `gfc_get_location_with_offset` converts a Fortran `locus` plus character offset into a GCC `location_t`.
- `gfc_get_location_range` builds a `locus` containing a GCC range location.
- `gfc_push_suppress_errors`, `gfc_pop_suppress_errors`, and `gfc_query_suppress_errors` manage nested diagnostic suppression.
- `gfc_buffer_error` and `gfc_buffered_p` control whether parser diagnostics are buffered instead of immediately flushed.
- `gfc_warning`, `gfc_warning_now_at`, `gfc_warning_now`, and `gfc_warning_internal` issue warning diagnostics with different buffering/location behavior.
- `gfc_error`, `gfc_error_opt`, `gfc_error_now`, `gfc_fatal_error`, and `gfc_internal_error` issue error, fatal, and ICE diagnostics.
- `gfc_notify_std`, `gfc_notification_std`, and `notify_std_msg` handle standard conformance errors/warnings from `GFC_STD_*` feature bits and compiler options.
- `gfc_clear_warning`, `gfc_warning_check`, `gfc_clear_error`, `gfc_error_flag_test`, and `gfc_error_check` manage saved diagnostics.
- `gfc_push_error`, `gfc_pop_error`, and `gfc_free_error` save, restore, and clear parser error states.
- `gfc_get_errors` reports accumulated warnings/errors; `gfc_errors_to_warnings` temporarily demotes errors.
- `gfc_diagnostics_init` and `gfc_diagnostics_finish` install and partially restore Fortran diagnostic formatting hooks.
- `gfc_print_wide_char` returns an escaped printable representation of a `gfc_char_t`.

## Control Flow

Initialization starts with `gfc_diagnostics_init`. It installs the Fortran text starter, span starter, finalizer, and format decoder into `global_dc`; sets caret markers to `1` and `2`; allocates the warning buffer and the active `gfc_error_buffer`; and points `pp_error_buffer` at that buffer.

Most diagnostics are created by constructing a `diagnostics::diagnostic_info`, a `rich_location`, and calling `gfc_report_diagnostic`. `gfc_report_diagnostic` temporarily sets `curr_diagnostic` so `gfc_format_decoder` can colorize `%C` and `%L` markers consistently with the current diagnostic kind.

Buffered diagnostics work by switching `global_dc` to `pp_error_buffer` or `pp_warning_buffer` when `buffered_p` is true. `gfc_error_check` and `gfc_warning_check` later flush those buffers to the real global diagnostic context. `gfc_clear_error` and `gfc_clear_warning` clear the relevant buffers without emission.

Parser ambiguity handling can save and restore diagnostic state through `gfc_push_error`, `gfc_pop_error`, and `gfc_free_error`. The static `gfc_move_error_buffer_from_to` moves buffered diagnostics and flags between `gfc_error_buffer` instances.

Standard notifications flow through `gfc_notify_std`. It computes which bits should warn from `gfc_option.warn_std` and which bits should error from `gfc_option.allow_std`, prefixes the user message with text from `notify_std_msg`, and emits either an error or warning unless suppression says otherwise.

Fortran-specific formatting happens in `gfc_format_decoder` and the text output hooks. `%C` uses `gfc_current_locus`, offset to the first offending character when possible; `%L` consumes a `locus *` argument. The decoder records one or two locations in the diagnostic and prints colored `(1)` or `(2)` markers. `gfc_diagnostic_text_starter` decides whether to print a caret/range block or a compact locus prefix and arranges Fortran's blank line before source snippets.

Cleanup in `gfc_diagnostics_finish` restores tree diagnostic defaults, keeps selected Fortran starter/finalizer behavior, resets caret chars to `^`, and deletes the allocated error buffer.

## Dependencies

The file includes `config.h`, `system.h`, `coretypes.h`, `options.h`, `gfortran.h`, `diagnostic.h`, `diagnostics/color.h`, `tree-diagnostic.h`, and `diagnostics/text-sink.h`.

It depends on GCC global diagnostic state (`global_dc`, `line_table`, diagnostic counters, pretty-printer APIs, `diagnostic_report_diagnostic`, `diagnostic_set_info`, `diagnostic_show_locus`, `tree_diagnostics_defaults`) and Fortran globals/options (`gfc_current_locus`, `gfc_option`, `inhibit_warnings`, `warnings_are_errors`). Location conversion uses the linemap API. Wide-character escaping depends on `gfc_wide_is_printable`.

## Integration Points

- Parser and resolver code call `gfc_error`, `gfc_warning`, `gfc_notify_std`, and related helpers for user-facing diagnostics.
- Ambiguous-match parser paths use buffering and push/pop error state to retain a useful diagnostic until a parse alternative is chosen.
- Middle-end diagnostics emitted while the Fortran front-end printer is active can fall through to `default_tree_printer` from `gfc_format_decoder`.
- Parse-tree dumping uses `gfc_print_wide_char` for character literal output.
- C prototype dumping in `dump-parse-tree.cc` uses `gfc_get_errors` and `gfc_error_now`.
- Location helpers bridge Fortran's `locus` representation to GCC `location_t` and rich ranges used by the diagnostic subsystem.

## Risks

- Buffer ownership and `global_dc->set_diagnostic_buffer` state must be balanced. Leaving a buffer installed would redirect unrelated diagnostics.
- `curr_diagnostic` must be valid while `%C` and `%L` are decoded; direct use of the decoder outside `gfc_report_diagnostic` would violate that assumption.
- `gfc_print_wide_char` returns a pointer to a static buffer, so callers must consume it before another call overwrites it.
- `gfc_get_location_with_offset` has two location modes: normal line-buffer locations and prebuilt `location_t` ranges signaled by `nextc == (gfc_char_t *) -1`. Mixing them incorrectly can trip checking assertions or produce bad columns.
- Suppression and `warnings_not_errors` alter diagnostic behavior globally within nested contexts. Missing pop/clear calls can hide real errors or demote later errors unexpectedly.
- `gfc_internal_error` exits immediately if prior errors exist, but otherwise reports an ICE and reaches `gcc_unreachable`; callers should not use it for recoverable states.
- `gfc_diagnostics_finish` intentionally keeps some Fortran hooks after calling tree defaults, so changes there can affect later diagnostic style during compiler shutdown.

## Test and Build Signals

- Build signal: this file depends on GCC diagnostic API signatures; changes in diagnostic classes, text sinks, pretty printers, or linemap APIs will surface here.
- Parser diagnostic tests should cover buffered errors, ambiguous parse alternatives, `%C` and `%L` markers, two-location diagnostics, caret output enabled/disabled, and clearing/flushing behavior.
- Standard-mode tests should cover warnings vs errors from `GFC_STD_*` bits, `-pedantic`-style warning options, `-Werror`, and suppression contexts.
- Location tests should exercise normal loci, range loci from `gfc_get_location_range`, offset handling, end-of-line behavior, and diagnostics with two source locations on the same line.
- Memory/state tests should watch for leaked or stale diagnostic buffers across initialization and finish, especially when fatal or internal errors interrupt normal flow.
