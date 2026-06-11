# Research: sources/bpf-next/drivers/infiniband/core/core_priv.h

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

## `sources/bpf-next/drivers/infiniband/core/core_priv.h`
Shared private RDMA core header, not CMA-specific. In this subset it mainly provides internal declarations that CMA and other core files consume for device/GID/cache/netlink/security/cgroup/counters support.

Important symbols and configuration:
- Netns glue: `struct rdma_dev_net`, `rdma_net_to_dev_net()`, `rdma_dev_net_id`.
- GID/cache APIs used by CMA/configfs: `ib_cache_gid_parse_type_str()`, `ib_cache_gid_type_str()`, `roce_gid_type_mask_support()`, GID add/del/default helpers.
- Address/netdev helpers used by CMA: `rdma_copy_src_l2_addr()`, `rdma_read_gid_attr_ndev_rcu()`, `roce_resolve_route_from_path()`, `ib_device_get_netdev()`, `ib_enum_*_roce_netdev*()`.
- Security and cgroup sections are compile-time conditional.

Dependencies and integration role:
- Central “friend” header for drivers/infiniband/core; CMA pulls it for GID-cache and networking internals that are not exposed in public headers.
- Also shared by unrelated core pieces in this subset (`counters.c`, `cq.c`).

Risks and study notes:
- This header exposes many cross-module internals; coupling is intentional but high.
- When tracing a helper in `cma.c`, check here first to see whether it is a core-private contract versus a public RDMA API.
