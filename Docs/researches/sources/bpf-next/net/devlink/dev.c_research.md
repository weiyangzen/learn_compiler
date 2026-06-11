# Research: sources/bpf-next/net/devlink/dev.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/dev.c`
- Purpose: implements major devlink generic-netlink operations for device objects: enumeration, reload, eswitch config, info/version reporting, flash update, selftests, and top-level notify flows.
- Important symbols:
  - Device NL serialization: `devlink_nl_fill()`, `devlink_nl_get_doit()`, dump helpers, `devlink_notify_*()`.
  - Reload machinery: invalid combination table, `devlink_reload()`, stats update helpers, `devlink_nl_reload_doit()`.
  - Feature-specific handlers: eswitch get/set, info get, flash update, compat helpers, selftests get/run.
  - Nested-devlink support: `devl_nested_devlink_set()` ties child devlinks into parent notifications.
- Dependencies: `devl_internal.h`, driver `devlink_ops`, firmware loader, generic netlink, reload/resource/rate helpers from sibling modules.
- Integration role: user-visible control surface for a devlink instance after `core.c` has created and registered it.
- Risks/study notes:
  - Reload semantics are strict: driver must implement `reload_down`/`reload_up`, must report `actions_performed`, and namespace migration is only allowed for `DRIVER_REINIT`.
  - Visible bug risk: in `devlink_nl_reload_doit()`, if a destination netns is acquired and rejected because the action is not `DRIVER_REINIT`, the early return does not visibly `put_net(dest_net)`.
  - Stats arrays encode action/limit pairs linearly; understanding `stat_idx = limit * __DEVLINK_RELOAD_ACTION_MAX + action` is key to decoding the ABI payload.
  - Flash component validation uses the driver’s own `info_get()` callback as a component-name discovery mechanism before flashing.
