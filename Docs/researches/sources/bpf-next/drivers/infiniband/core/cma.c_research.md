# Research: sources/bpf-next/drivers/infiniband/core/cma.c

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

## `sources/bpf-next/drivers/infiniband/core/cma.c`
Core RDMA Connection Manager implementation for kernel/user `rdma_cm_id` objects across InfiniBand, RoCE, and iWARP. It owns the CMA state machine, address/route resolution, listener binding, CM event translation, QP setup transitions, multicast joins, and device hotplug/removal handling.

Important symbols and configuration:
- Global state: `cma_client`, `sa_client`, `dev_list`, `listen_any_list`, `lock`, `id_table`, `id_table_lock`, `cma_wq`, `cma_pernet_id`.
- Per-net bind registries: `struct cma_pernet` with `xarray` tables for `RDMA_PS_TCP/UDP/IPOIB/IB`.
- Key private types: `struct cma_device`, `struct rdma_bind_list`, `struct cma_multicast`, `struct cma_work`, `struct cma_hdr`, `struct cma_req_info`.
- FSM helpers: `cma_comp_exch()`, `destroy_id_handler_unlock()`, `cma_cancel_operation()`.
- Main exported API surface: `__rdma_create_kernel_id()`, `rdma_create_user_id()`, `rdma_create_qp()`, `rdma_destroy_qp()`, `rdma_init_qp_attr()`, `rdma_resolve_addr()`, `rdma_resolve_route()`, `rdma_bind_addr()`, `rdma_listen()`, `rdma_connect()`, `rdma_accept()`, `rdma_reject()`, `rdma_disconnect()`, multicast helpers, and IB service lookup.
- Tunables/constants: `CMA_CM_RESPONSE_TIMEOUT`, `CMA_MAX_CM_RETRIES`, `CMA_IBOE_PACKET_LIFETIME`, preferred RoCE GID type.

Dependencies and integration role:
- Heavily coupled to kernel RDMA subsystems: `rdma_cm`, `ib_cm`, `ib_sa`, `iw_cm`, GID cache, restrack, tracepoints, and network stack route/neigh/netdev callbacks.
- Integrates configfs via `cma_configfs_init()/exit()` and trace events via `trace_cm_*`.
- Uses per-net bind tables plus `id_table` red-black tree to map active RoCE route destinations for netevent-based address change/unreachability signaling.

Risks and study notes:
- Concurrency is the main hazard: state is guarded by both `handler_mutex` and `id_priv->lock`; device/global lists use `lock`; asynchronous work and notifier paths can race with destroy/remove.
- Lifetime handling is intricate: explicit refcounts/completions on both `rdma_id_private` and `cma_device`, plus nested destroy paths after callback failure.
- Transport branching is pervasive; study by path: address bind/resolve, route resolve, passive request handling, active connect, disconnect, multicast.
- Pay attention to netns/netdev validation (`validate_net_dev`, `cma_ib_id_from_event`) and to RoCE-specific path-record synthesis (`cma_resolve_iboe_route`), since these hide a lot of policy.
