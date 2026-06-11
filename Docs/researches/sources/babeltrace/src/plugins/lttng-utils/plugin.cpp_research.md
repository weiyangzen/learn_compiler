# Research: sources/babeltrace/src/plugins/lttng-utils/plugin.cpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/plugin.cpp`
Purpose: registers the `lttng-utils` plugin and its `debug-info` filter component with Babeltrace.

Important symbols/configuration: `BT_PLUGIN_WITH_ID(lttng_utils, "lttng-utils")`; filter class ID/name `debug_info` / `"debug-info"`; hooks include init/finalize, supported-MIP negotiation, iterator init/finalize, seek-beginning support, and `debug_info_msg_iter_next`.

Dependencies: Babeltrace2 plugin registration macros and `debug-info/debug-info.hpp` for callback symbols.

Integration role: plugin entrypoint; without this file the debug-info component would not be discoverable by the Babeltrace plugin loader.

Risks: registration is macro-driven, so signature mismatches show up at build/link time rather than here; all behavior is delegated to symbols declared elsewhere.

Study notes: this file is the manifest of the exported filter surface, not the implementation.
