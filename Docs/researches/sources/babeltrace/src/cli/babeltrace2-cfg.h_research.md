# Research: sources/babeltrace/src/cli/babeltrace2-cfg.h

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-cfg.h`
Purpose: defines the in-memory CLI configuration model consumed by the executable.

Important symbols/configuration: `enum bt_config_command`; `struct bt_config_component` stores component class identity, params, instance name, and log level; `struct bt_config_connection` stores endpoint names, port globs, and original arg; `struct bt_config` carries global plugin paths plus command-specific unions for run/help/query/print modes; `bt_config_get_component()` returns a refcounted array element.

Dependencies/integration/risk/study notes: depends on `bt_object`, GLib, and Babeltrace value/component-class types; this is the ABI between parsing and execution; study ownership carefully because arrays own objects via destroy callbacks while helper accessors increment refs.
