# Research: sources/bpf-next/net/devlink/dpipe.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/dpipe.c`
- Purpose: devlink dpipe support for describing packet-processing tables, headers, matches/actions, entries, and counter toggles over generic netlink.
- Important symbols:
  - Built-in headers: exported `devlink_dpipe_header_ethernet`, `_ipv4`, `_ipv6` and their field arrays.
  - Serialization helpers: `devlink_dpipe_match_put()`, `devlink_dpipe_action_put()`, `devlink_dpipe_table_put()`, `devlink_dpipe_entry_put()`, header/field dump helpers.
  - Multi-message dumping: `devlink_dpipe_tables_fill()`, `devlink_dpipe_entries_fill()`, `devlink_dpipe_headers_fill()`.
  - Registration APIs: `devl_dpipe_headers_register()`, `devl_dpipe_table_register()`, `devl_dpipe_table_unregister()`, `devl_dpipe_table_resource_set()`.
- Dependencies: devlink netlink family, driver-provided `devlink_dpipe_table_ops`, RCU list iteration, and generic NL multipart replies.
- Integration role: exposes hardware pipeline metadata/entries to userspace while letting drivers register tables and headers at runtime.
- Risks/study notes:
  - Table/header/entry dumps are manually chunked across multipart replies; drivers need to make `*_dump()` callbacks restart-safe enough for this transport style.
  - `devlink_dpipe_table_find()` uses RCU iteration and lockdep-based assumptions; caller locking context matters.
  - Counter enablement can be internal or externally controlled via `counter_control_extern`; `counters_set_update()` is the visible sync hook into driver state.
