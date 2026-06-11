# Research: sources/babeltrace/src/autodisc/autodisc.c

Source group: `group-000007-6c2698305235`
Grouped report: `Docs/researches/groups/group-000007-6c2698305235_research.md`

## `sources/babeltrace/src/autodisc/autodisc.c`
- Purpose: source auto-discovery engine that queries source component classes with `"babeltrace.support-info"` to assign user inputs to the best plugin/component, including recursive filesystem traversal.
- Important symbols: result lifecycle helpers, `auto_source_discovery_add`, `convert_weight_value`, `simple_query`, `support_info_query_all_sources`, and directory recursion helpers. Winner selection is by highest returned `weight`, with optional grouping.
- Dependencies/integration: tightly coupled to Babeltrace runtime types (`bt_plugin`, `bt_component_class_source`, `bt_query_executor`, `bt_value`) plus GLib collections and filesystem helpers. Used by CLI/Python higher layers to turn arbitrary inputs into source component specs.
- Risks/study notes: query protocol is convention-based (`weight` and optional `group` in result maps). Recursive directory probing can be expensive; interruption support exists and grouping logic merges matching `(plugin, source_cc, group)` buckets while preserving original input indices.
