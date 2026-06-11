# Research: sources/bpf-next/net/devlink/linecard.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/linecard.c`
- Purpose: implements devlink linecard objects, their netlink representation, supported-type inventory, provisioning/unprovisioning state machine, and optional nested-devlink attachment.
- Important symbols:
  - Core objects: `struct devlink_linecard`, `struct devlink_linecard_type`.
  - Netlink: `devlink_nl_linecard_fill()`, GET/SET handlers, dump helper, register/unregister notifications.
  - State transitions: `devlink_linecard_type_set()/unset()`, `devlink_linecard_provision_set()/clear()/fail()`, `activate()/deactivate()`.
  - Lifecycle: `devl_linecard_create()`, `devl_linecard_destroy()`, supported-types init/fini.
- Dependencies: devlink lock plus per-linecard `state_lock`, devlink relationship APIs from `core.c`, generic netlink family.
- Integration role: models pluggable or provisionable linecards beneath a devlink instance and optionally links them to nested child devlinks.
- Risks/study notes:
  - Provisioning is explicitly asynchronous-capable: ops may complete later, and helper setters update visible state/notifications afterward.
  - State transitions are guarded by `state_lock`, not the devlink instance lock alone; both layers matter.
  - Visible inconsistency: `devlink_linecard_nested_dl_set()` is documented as attach/detach with `NULL` meaning detach, but the implementation unconditionally calls `devlink_rel_nested_in_add()` and does not handle `NULL`.
  - Error paths intentionally collapse failed unprovision/provision back to `UNPROVISIONED`, which simplifies future operations but may hide intermediate failure detail in state.
