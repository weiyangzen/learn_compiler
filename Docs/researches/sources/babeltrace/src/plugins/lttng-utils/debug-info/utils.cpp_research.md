# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/utils.cpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/utils.cpp`
Purpose: small debug-info helper utilities for path handling and event-common-context eligibility checks.

Important symbols/configuration: `get_filename_from_path()` returns the last path element without allocating; `is_event_common_ctx_dbg_info_compatible()` requires absence of the debug-info member plus `ip` as unsigned integer and `vpid` as signed 32-bit integer.

Dependencies: Babeltrace2 field-class inspection APIs and constants from `debug-info.hpp` such as `IP_FIELD_NAME` and `VPID_FIELD_NAME`.

Integration role: used by metadata-copy code to decide whether it can safely inject the debug-info structure into common context.

Risks: `get_filename_from_path()` returns the original string on trailing slash or “error”, which is simple but ambiguous; compatibility logic is strict and schema-dependent, so traces with semantically equivalent but differently typed fields will be skipped.

Study notes: this file captures the plugin’s minimum schema contract for debug-info enrichment.
