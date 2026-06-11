# Research: sources/bpf-next/net/devlink/resource.c

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/resource.c`
- Purpose: implements hierarchical devlink resources, size validation/update, occupancy reporting, and resource dump/set netlink operations for device- and port-scoped resources.
- Important symbols/config:
  - `struct devlink_resource` stores tree topology, current/new size, size validity, size parameters, and optional occupancy callback.
  - Tree traversal via recursive `__devlink_resource_find()`.
  - Validation:
    - `devlink_resource_validate_size()` checks min/max/granularity.
    - `devlink_resource_validate_children()` ensures children total does not exceed parent `size_new`.
  - Serialization:
    - `devlink_resource_size_params_put()`
    - `devlink_resource_occ_put()`
    - recursive `devlink_resource_put()`
  - Netlink handlers:
    - `devlink_nl_resource_set_doit()`
    - `devlink_nl_resource_dump_doit()`
    - `devlink_nl_resource_dump_dumpit()`
  - Registration APIs: `devl_resource_register()`, `devl_port_resource_register()`, unregister helpers, `devl_resource_size_get()`, occupancy getter register/unregister.
- Dependencies: `devl_internal.h`, list-based trees under `devlink->resource_list` or `devlink_port->resource_list`, generic-netlink reply helpers, driver occupancy callbacks.
- Integration role:
  - Models reload-sensitive configurable resources and exposes them through `DEVLINK_CMD_RESOURCE_*`.
  - Supports both one-shot reply dumping and paginated dumpit traversal, including optional scope-mask filtering between device and port resources.
- Risks:
  - `devlink_nl_resource_set_doit()` only revalidates the changed resource and immediate parent; deeper ancestor validity propagation is not visible here.
  - Recursive serialization/tree management assumes acyclic, well-formed trees from registration path.
  - Resource dump message splitting is manual and somewhat intricate; partial message handling depends on cursor state correctness.
- Study notes: distinguish `size` vs `size_new`: userspace can stage new sizes, and drivers later consume them with `devl_resource_size_get()`.
