# Research: sources/babeltrace/src/lib/lib-logging.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/lib-logging.c`
Purpose: implements the library’s custom `%!` log formatter for nearly every internal object type and exports the low-level logging functions used throughout libbabeltrace2. Important symbols are the `format_*()` family, `handle_conversion_specifier_bt()`, `bt_lib_log_v()`, `bt_lib_log()`, and `bt_lib_maybe_log_and_append_cause()`. Dependencies are broad: graph, plugin, trace IR, values, object pools, errors, and common formatting helpers; integration role is cross-cutting observability and error-cause enrichment. Risks/study notes: this file encodes a large amount of structural knowledge about private types, so any internal struct change can silently desynchronize logs; it is also ABI-adjacent because Python plugin support calls these exported functions.
