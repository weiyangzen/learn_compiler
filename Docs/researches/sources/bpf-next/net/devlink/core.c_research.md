# Research: sources/bpf-next/net/devlink/core.c

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/core.c`
- Purpose: owns global devlink instance lifecycle, xarray indexing, registration state, refcounting/RCU release, namespace handling, and nested-devlink relationship infrastructure.
- Important symbols:
  - Global registries: `devlinks` xarray, `devlink_rels` xarray, `DEVLINK_REGISTERED`/`DEVLINK_REL_IN_USE` marks.
  - Lifetime/refcount: `devlink_try_get()`, `devlink_put()`, `devlink_release()`, `__devlink_alloc()`, `devlink_free()`.
  - Registration: `devl_register()`, `devl_unregister()`, wrappers `devlink_register()`/`devlink_unregister()`.
  - Nested relationships: `struct devlink_rel`, `devlink_rel_nested_in_add()`, `devlink_rel_nested_in_notify()`, delayed work callback.
  - Namespace handling: `devlink_pernet_pre_exit()` reloads devices into `init_net` during netns teardown.
- Dependencies: xarray, RCU work, pernet subsystem registration, generic netlink family from `netlink.c`, and notifier hooks like `devlink_port_netdevice_event`.
- Integration role: foundational infrastructure used by the rest of devlink; other files assume the lock/refcount/registered-state model defined here.
- Risks/study notes:
  - Relationship cleanup/notification is deferred work plus xarray marks plus refcounts; that path is easy to misread without tracking `DEVLINK_REL_IN_USE`.
  - `devl_register()` marks the instance registered before notifications; consumers must use the lock plus `devl_is_registered()` discipline shown here.
  - Namespace exit forces driver reload into `init_net`; that is a strong semantic contract for drivers implementing reload.
  - Allocation permits “index-only” instances with no backing `struct device`, using `dev_name_index` as synthetic identity.
