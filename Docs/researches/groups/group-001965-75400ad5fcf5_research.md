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

## `sources/bpf-next/drivers/infiniband/core/cma_configfs.c`
Configfs frontend for CMA device-level defaults. It exposes per-device, per-port attributes under a `rdma_cm` subsystem so administrators can inspect/change default RoCE GID mode and default RoCE TOS.

Important symbols and configuration:
- Hierarchy types: `struct cma_dev_group` and `struct cma_dev_port_group`.
- Lookup helpers: `filter_by_name()`, `cma_configfs_params_get()/put()`.
- Exposed attributes: `default_roce_mode` and `default_roce_tos` via `CONFIGFS_ATTR`.
- Subsystem wiring: `make_cma_dev()`, `drop_cma_dev()`, `cma_subsys_group_ops`, `cma_configfs_init()/exit()`.

Dependencies and integration role:
- Depends on CMA internals from `cma_priv.h`: `cma_enum_devices_by_ibdev()`, `cma_get/set_default_gid_type()`, `cma_get/set_default_roce_tos()`, `cma_get_ib_dev()`.
- Uses IB cache helpers from `core_priv.h` for GID type string parsing/rendering.
- Mirrors live CMA devices by name; each device group contains a `ports/` group with numbered port subgroups.

Risks and study notes:
- Runtime lookup is name-based; if device naming changes, configfs lookup semantics depend on `dev_name(&ib_dev->dev)`.
- Lifetime is split between configfs group release hooks and CMA device refcounting; read `make_cma_ports()`, `release_cma_ports_group()`, and `release_cma_dev()` together.
- No policy beyond bounds/parsing; actual validation is delegated to CMA core setters.

## `sources/bpf-next/drivers/infiniband/core/cma_priv.h`
Private header for CMA internals. It declares the CMA FSM states, the private `rdma_cm_id` wrapper, configfs hooks, and the small public-to-core bridge used by `cma_configfs.c`.

Important symbols and configuration:
- `enum rdma_cm_state` defines the internal FSM, including async/query/removal states.
- `struct rdma_id_private` extends `struct rdma_cm_id` with bind ownership, device/listen linkage, multicast list, CM handles (`ib`/`iw`), locking, refcount/completion, QP-related fields, addressing flags, GID type, restrack, and ECE fields.
- Configfs is compile-time gated by `CONFIG_INFINIBAND_ADDR_TRANS_CONFIGFS`.
- Declares CMA device helpers: enumerate devices, refcount ops, default GID/TOS getters/setters, and `cma_get_ib_dev()`.

Dependencies and integration role:
- Shared between CMA core, configfs, and trace code.
- Encodes the data layout assumptions used throughout `cma.c`, especially unions for list membership and the split between `handler_mutex`, `qp_mutex`, and `lock`.

Risks and study notes:
- The unions for list membership are compact but easy to misuse; each field is valid only in specific object roles.
- Bitfield-ish state flags (`tos_set`, `timeout_set`, `min_rnr_timer_set`, `used_resolve_ip`) are central to subtle control flow in `cma.c`.
- This header is the best map for understanding object lifetime and synchronization before reading the implementation.

## `sources/bpf-next/drivers/infiniband/core/cma_trace.c`
Minimal tracepoint instantiation unit for CMA. Its only job is to define `CREATE_TRACE_POINTS` and include `cma_trace.h` so the trace events become real definitions in one translation unit.

Important symbols and configuration:
- `#define CREATE_TRACE_POINTS`
- Includes `cma_priv.h` and `cma_trace.h`.

Dependencies and integration role:
- Pairs with `cma_trace.h`; all `trace_cm_*` calls in `cma.c` resolve through this compilation unit.

Risks and study notes:
- Low logic risk; the main thing to remember is that only one C file should define `CREATE_TRACE_POINTS` for a given trace header.

## `sources/bpf-next/drivers/infiniband/core/cma_trace.h`
Tracepoint definitions for the RDMA CMA. It provides stable instrumentation around the CMA FSM, QP lifecycle, request handling, event callbacks, and device add/remove.

Important symbols and configuration:
- Event classes: `cma_fsm_class`, `cma_qp_class`, `cma_client_class`.
- Concrete events include `cm_send_req`, `cm_send_rep`, `cm_send_rtu`, `cm_send_rej`, `cm_disconnect`, `cm_id_attach`, `cm_qp_create`, `cm_req_handler`, `cm_event_handler`, `cm_event_done`, `cm_add_one`, `cm_remove_one`.
- Uses `TRACE_DEFINE_ENUM` plus `rdma_show_qp_type()` to print QP types symbolically.
- Stores `cm_id` from `id_priv->res.id`, `tos`, QP number, and raw source/destination socket addresses.

Dependencies and integration role:
- Depends on `trace/misc/rdma.h` for symbolic printers such as `rdma_show_cm_event()` and `rdma_show_ib_cm_event()`.
- Included by CMA core for observability without affecting control flow.

Risks and study notes:
- Trace schemas assume `sockaddr_in6`-sized buffers for all addresses; printing relies on kernel `%pISpc` formatting.
- Good entry point for operational understanding: the event names mirror CMA state transitions and packet sends closely.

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

## `sources/bpf-next/drivers/infiniband/core/counters.c`
Implements RDMA port/QP counter management, including manual and auto-binding of counters to QPs, mode switching, hardware stat querying, and restrack integration.

Important symbols and configuration:
- Mode logic: `__counter_set_mode()`, `rdma_counter_set_auto_mode()`, `ALL_AUTO_MODE_MASKS`.
- Binding/allocation path: `alloc_and_bind()`, `__rdma_counter_bind_qp()`, `rdma_counter_bind_qp_auto()`, `rdma_counter_bind_qpn()`, `rdma_counter_bind_qpn_alloc()`, `rdma_counter_unbind_qp()`, `rdma_counter_unbind_qpn()`.
- Lifetime/statistics: `rdma_counter_free()`, `counter_release()`, `counter_history_stat_update()`, `rdma_counter_query_stats()`, `rdma_counter_get_hwstat_value()`.
- Init/teardown: `rdma_counter_init()`, `rdma_counter_release()`.

Dependencies and integration role:
- Depends on device ops for counter allocation/binding/unbinding/stat updates.
- Uses restrack (`RDMA_RESTRACK_COUNTER`, `RDMA_RESTRACK_QP`) to find live counters/QPs and to preserve ownership/task context.
- Integrates per-port mode and historical stats through `dev->port_data[port].port_counter`.

Risks and study notes:
- Auto mode is restrictive by design: only `QP_TYPE` and `PID` masks are allowed, and mode changes are blocked if counters are already bound.
- Locking mixes per-counter, per-port, and restrack xarray traversal; read `rdma_get_counter_auto_mode()` and `get_running_counters_hwstat_sum()` carefully.
- `rdma_counter_init()` has a likely cleanup bug in the failure loop: it iterates with `i` but indexes `port_counter` using `port`; worth re-checking in the full tree.

## `sources/bpf-next/drivers/infiniband/core/cq.c`
Kernel completion queue allocation and polling infrastructure. It wraps device CQ ops with standardized polling contexts, shared CQ pooling, and optional RDMA DIM moderation.

Important symbols and configuration:
- Poll constants: `IB_MAX_SHARED_CQ_SZ`, `IB_POLL_BATCH`, `IB_POLL_BATCH_DIRECT`, IRQ/workqueue budgets, `IB_POLL_FLAGS`.
- DIM support: `rdma_dim_prof[]`, `rdma_dim_init()`, `rdma_dim_destroy()`, `ib_cq_rdma_dim_work()`.
- Polling paths: `__ib_process_cq()`, `ib_process_cq_direct()`, `ib_poll_handler()`, `ib_cq_poll_work()`, and context-specific completion handlers.
- CQ lifecycle: `__ib_alloc_cq()`, `__ib_alloc_cq_any()`, `ib_free_cq()`.
- Shared pool logic: `ib_alloc_cqs()`, `ib_cq_pool_get()`, `ib_cq_pool_put()`, `ib_cq_pool_cleanup()`.

Dependencies and integration role:
- Relies on `ib_device` CQ ops: create/destroy/modify/poll/notify and optional pre/post destroy hooks.
- Uses workqueues, irq_poll, restrack, and tracepoints from `trace/events/rdma_core.h`.
- Provides the common in-kernel CQ abstraction used by upper-layer protocols and drivers.

Risks and study notes:
- Shared CQ pools only apply to non-direct polling contexts; direct polling bypasses automatic scheduling.
- Correctness depends on caller discipline around `usecnt` and `cqe_used`; `ib_free_cq()` asserts both are zero.
- DIM is opt-in and only active when device ops support `modify_cq`; read with the polling handlers to understand moderation feedback.
