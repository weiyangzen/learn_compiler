# Research: sources/bpf-next/drivers/infiniband/core/nldev.c

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/nldev.c`
- Purpose: implementation of the `RDMA_NL_NLDEV` netlink client, exposing RDMA devices, ports, resources, counters, FRMR pools, and monitor notifications to userspace.
- Important symbols/config:
  - Large `nldev_policy[]` defines the userspace attribute ABI and expected types/sizes.
  - `nldev_cb_table` maps each `RDMA_NLDEV_CMD_*` command to `.doit`/`.dump` handlers and admin-only flags.
  - Global `privileged_qkey` toggles whether unprivileged users may specify controlled QKEYs; exposed via `rdma_nl_get_privileged_qkey()`.
  - Resource dump machinery is generic: `fill_entries[]`, `res_get_common_doit()`, and `res_get_common_dumpit()` dispatch per restrack type using `fill_res_*_entry` callbacks.
- Dependencies:
  - RDMA core objects and restrack infrastructure (`rdma_restrack_*`, `ib_device_get_by_index`, `ib_query_qp`, `ib_query_port`).
  - CMA, uverbs, FRMR pool, and device-subdevice helpers through included private headers.
  - Netlink transport from `netlink.c` via `rdma_nl_register()`/`rdma_nl_unicast()`/`rdma_nl_multicast()`.
- Integration role:
  - Serves as the main administrative and introspection userspace interface for RDMA core state.
  - Uses device ops hooks (`fill_res_*`, raw fill hooks, `fill_stat_mr_entry`, link ops, FRMR pool setters) to extend generic reporting with driver-specific details.
  - Emits monitor multicast events (`RDMA_REGISTER_EVENT`, attach/detach, rename, etc.) for observers.
- Risks:
  - ABI surface is large; changing attribute meanings/order/types breaks userspace tools.
  - Many handlers mix capability gating, namespace filtering, and per-resource visibility rules; security-sensitive fields like keys are conditionally exposed only to admin.
  - Dump paths iterate xarrays/RB trees while building variable-length nested netlink messages; partial dumps and restart indices must remain consistent.
  - Some behavior is explicitly driver-specific, e.g. `.dellink` comment mentions RXE while generic code invokes driver link ops.
- Study notes:
  - Read top-down by feature: device/port info, restrack resource dumps, stats/counters, link creation/deletion, system settings, FRMR pools, monitor events.
  - `fill_res_name_pid()` captures the user/kernel distinction in most resource reports.
  - The “raw” resource commands are admin-only and require driver callbacks; they are separate from normal resource summaries.
