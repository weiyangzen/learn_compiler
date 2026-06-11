# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/debug-info.cpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/debug-info.cpp`
- Purpose: implements the `lttng-utils.debug-info` filter component that mirrors incoming Trace IR messages while enriching event common context with resolved `bin`/`func`/`src` strings.
- Important symbols/config: `debug_info_component` stores parameters (`debug-info-field-name`, `debug-info-dir`, `target-prefix`, `full-path`); `debug_info_msg_iter` owns upstream iterator, IR maps, per-trace debug state, and FD cache; `debug_info` tracks per-trace/per-vpid binary maps and statedump quarks.
- Dependencies/integration: relies on `bin-info`, `trace-ir-data-copy`, `trace-ir-mapping`, FD caching, and param validation; hooks into Babeltrace filter init/finalize/iterator lifecycle and copies every upstream message into a mapped output trace graph.
- Risks/study notes: `update_event_statedump_if_needed()` only dispatches events whose name starts with `lttng_ust_statedump`, yet `handle_event_statedump()` also contains `lttng_ust_dl:*` and `lttng_ust_lib:*` handlers, so those load/unload paths appear unreachable from the visible code; `handle_event_lib_unload()` asserts removal success, which can abort on unmatched unloads; the IP-to-debug-info cache is not pruned on unload/remap, and the file itself contains a FIXME about bounded cache/invalidations; discarded-events/packets handlers appear to set counts when `get_count()` reports `NOT_AVAILABLE`, which is likely reversed logic.
