# Research: sources/gcc/gcc/diagnostics/context.cc

## Purpose
Implements the runtime core of GCC diagnostics: context initialization, option propagation, diagnostic filtering/classification, sink fan-out, counters, fix-it serialization, crash handling, and selected selftests.

## Important APIs/Data Structures
Key entry points are `context::initialize`, `finish`, `report_diagnostic`, `diagnostic_impl`, `diagnostic_n_impl`, `emit_diagnostic_with_group`, `report_verbatim`, `report_global_digraph`, and group-management helpers. Supporting structures include `column_policy`, `location_print_policy`, sink lists, URLifier stack nodes, the per-kind `counters`, and `m_diagnostic_groups` state for grouping/nesting and note inhibition.

## Control Flow
Initialization seeds printers, file cache, default sink, option state, logging, text-art theme, and environment-derived extra-output modes. Reporting begins inside a required group, adjusts severity (`pedwarn`, `-Werror`, pragma state, permissive mode), rejects disabled/system-header diagnostics, increments counters, formats the message separately for each sink, emits extra parseable fix-it output, possibly records fix-its into `m_fixits_change_set`, and finally performs fatal/ICE post-actions. `finish` finalizes sink extensions, unwinds open groups, clears buffers, and destroys owned resources.

## Dependencies
Depends on almost every diagnostics subsystem piece: `color`, `url`, `metadata`, `paths`, `client-data-hooks`, `diagram`, `sink` and concrete sinks, `changes`, file caching, buffering, logging, text-art themes, libbacktrace, internationalization (`_`, `ngettext`), and line-map/source-location services.

## Integration Points
This is the junction point for frontends calling `warning`, `error`, `inform`, and related wrappers. Sinks consume formatted diagnostics, SARIF setup uses `output_format_init`, fix-it machinery feeds `changes::change_set`, and client metadata flows through `client_data_hooks`. Many subsystems only become live when the context drives them from here.

## Risks
This file is a large orchestration unit with many responsibilities, so subtle state interactions are the main risk: recursion during error reporting, note inhibition across nested groups, lifetime management of raw owned pointers, and environment-sensitive behavior for colors, URLs, and logging. Since sink formatting reruns `pp_format` per sink, any format side effects must stay idempotent.

## Test/Build Signals
Contains selftests for escaped-string printing, parseable fix-it formatting, column-origin/unit conversions, location formatting, and numeric helpers. Comments note that `context_cc_tests` has language-specific assumptions and is intentionally run from C/C++ test entry points rather than the generic diagnostics selftest bundle.
