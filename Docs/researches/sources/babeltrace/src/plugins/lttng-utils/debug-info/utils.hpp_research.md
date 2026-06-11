# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/utils.hpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/utils.hpp`
Purpose: declares the two utility helpers used inside the debug-info plugin.

Important symbols/configuration: `get_filename_from_path()`, `is_event_common_ctx_dbg_info_compatible()`.

Dependencies: `stdbool.h` and Babeltrace2 types.

Integration role: small shared interface for utility logic.

Risks: none beyond the implementation semantics in `utils.cpp`.

Study notes: this header is mainly useful for locating the compatibility predicate used during metadata mutation.
