# Research: sources/bpf-next/drivers/infiniband/core/cma_priv.h

Source group: `group-001965-75400ad5fcf5`
Grouped report: `Docs/researches/groups/group-001965-75400ad5fcf5_research.md`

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
