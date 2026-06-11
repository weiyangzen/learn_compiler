# Research: sources/babeltrace/src/autodisc/autodisc.h

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/autodisc/autodisc.h`
- Purpose: public/internal header for the autodiscovery subsystem state and status API.
- Important symbols: `struct auto_source_discovery`, `struct auto_source_discovery_result`, `auto_source_discovery_status`, and init/fini/discovery functions.
- Dependencies/integration: exposes GLib `GPtrArray` storage and Babeltrace `bt_value` arrays directly, so consumers are expected to understand both ecosystems.
- Risks/study notes: `plugin_name` and `source_cc_name` are borrowed; `group`, `inputs`, and `original_input_indices` are owned by each result.
