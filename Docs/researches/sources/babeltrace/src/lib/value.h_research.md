# Research: sources/babeltrace/src/lib/value.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/value.h`
Defines the internal `bt_value` hierarchy and layouts for all concrete value types. Important ABI/configuration details are the `type` tag, `frozen` bit, container representations (`GPtrArray`, `GHashTable`), and the dev-mode-only `bt_value_freeze` macro. Risk/study note: `struct bt_value_integer` names its union fields as `i`/`u` with types that appear swapped semantically, which is layout-safe but easy to misuse.
