# Research: sources/bpf-next/drivers/infiniband/core/counters.c

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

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
