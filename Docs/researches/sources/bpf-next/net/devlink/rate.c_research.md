# Research: sources/bpf-next/net/devlink/rate.c

Source group: `group-004055-d11aa960f609`
Grouped report: `Docs/researches/groups/group-004055-d11aa960f609_research.md`

## `sources/bpf-next/net/devlink/rate.c`
- Purpose: implements devlink rate hierarchy objects (leafs tied to ports, free-standing nodes), their netlink CRUD/set operations, parent-child relationships, TC bandwidth handling, and notification.
- Important symbols/config:
  - Type helpers: `devlink_rate_is_leaf()`, `devlink_rate_is_node()`.
  - Lookup paths:
    - leaf by `DEVLINK_ATTR_PORT_INDEX`
    - node by `DEVLINK_ATTR_RATE_NODE_NAME`
    - generic `devlink_rate_get_from_info()`
  - Serialization: `devlink_rate_put_tc_bws()` and `devlink_nl_rate_fill()`.
  - Parent management:
    - `devlink_nl_rate_parent_node_set()`
    - `devlink_rate_is_parent_node()` prevents cycles for node reassignment.
  - TC bandwidth parsing requires all `DEVLINK_RATE_TCS_MAX` entries and rejects duplicate indices.
  - Command handlers: `devlink_nl_rate_get_*`, `devlink_nl_rate_set_doit()`, `devlink_nl_rate_new_doit()`, `devlink_nl_rate_del_doit()`.
  - Driver-facing creation/destruction APIs: `devl_rate_node_create()`, `devl_rate_leaf_create/destroy()`, `devl_rate_nodes_destroy()`.
- Dependencies: `devl_internal.h`, port lookup from `port.c`, driver `devlink_ops` rate callbacks, list-based `devlink->rate_list`, refcounts for node children.
- Integration role:
  - Provides hierarchical QoS/rate object management exposed through `DEVLINK_CMD_RATE_*`.
  - Keeps in-memory mirror fields (`tx_share`, `tx_max`, `tc_bw`, parent pointer) synchronized after successful driver callbacks.
- Risks:
  - Node deletion is blocked only by `refcount > 1`; correctness assumes all parent references are consistently refcounted.
  - Parent reassignment updates driver state before local parent pointer/refcount changes; failure paths are clean, but ordering is important.
  - `devlink_nl_rate_tc_bw_set()` parses repeated attrs from the raw netlink message rather than `info->attrs`, so malformed nesting patterns matter.
  - Names that are pure decimal strings are rejected to avoid ambiguity with port-index style identification.
- Study notes: the key split is leaf vs node. Almost every setter branches on object type and dispatches to separate `devlink_ops` methods.
