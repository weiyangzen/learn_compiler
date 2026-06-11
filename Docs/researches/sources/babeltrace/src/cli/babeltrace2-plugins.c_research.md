# Research: sources/babeltrace/src/cli/babeltrace2-plugins.c

Source group: `group-000010-d8f94f8403ee`
Grouped report: `Docs/researches/groups/group-000010-d8f94f8403ee_research.md`

## `sources/babeltrace/src/cli/babeltrace2-plugins.c`
Purpose: loads static and dynamic plugins once and maintains a global registry for lookup by name or index.

Important symbols/configuration: global `loaded_plugins`; `init_loaded_plugins()`/`fini_loaded_plugins()` manage lifecycle; `borrow_loaded_plugin_by_name()` performs name-based lookup; `load_static_plugins()` and `load_dynamic_plugins()` populate the registry; `add_to_loaded_plugins()` deduplicates by plugin name, preferring first-loaded static plugins; `require_loaded_plugins()` caches first-load success/failure.

Dependencies/integration/risk/study notes: depends on Babeltrace plugin discovery APIs and GLib arrays; used by CLI command execution, auto-discovery, and component-class lookup; risks include global singleton state, duplicate-name shadowing, and cached failure/success behavior that assumes single-process initialization semantics.
