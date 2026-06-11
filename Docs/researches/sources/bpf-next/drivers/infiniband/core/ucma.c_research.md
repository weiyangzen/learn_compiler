# Research: sources/bpf-next/drivers/infiniband/core/ucma.c

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/ucma.c`
Purpose: userspace RDMA CM endpoint for `/dev/infiniband/rdma_cm`. It translates `RDMA_USER_CM_CMD_*` write commands into `rdma_cm` operations, maintains per-fd CM contexts, queues async CM events, and exposes ABI/version/sysctl state.

Important symbols/configuration:
- `max_backlog` plus `ucma_ctl_table`: runtime sysctl `net/rdma_ucm/max_backlog`.
- `struct ucma_file`: per-open state with `ctx_list`, `event_list`, `poll_wait`, and `mut`.
- `struct ucma_context`: CM object wrapper with xarray ID, refcount/completion, `rdma_cm_id *cm_id`, backlog, multicast list, and deferred `close_work`.
- `ctx_table` / `multicast_table`: global xarrays for userspace-visible IDs.
- `ucma_cmd_table[]`: ABI dispatch table from `rdma_ucm_cmd_hdr.cmd` to handlers.
- `ucma_misc`, `abi_version_show()`, `rdma_cma_client`: device registration and netlink ABI reporting.

Dependencies:
- Core RDMA CM APIs: `rdma_create_user_id`, `rdma_bind_addr`, `rdma_resolve_*`, `rdma_connect_ece`, `rdma_accept_ece`, `rdma_join_multicast`, `rdma_destroy_id`.
- IB/RDMA marshalling helpers: `ib_copy_ah_attr_to_user`, `ib_copy_path_rec_to_user`, `ib_sa_pack_path`, `rdma_read_gids`, `rdma_get_service_id`.
- Kernel lifetime/sync primitives: xarray, workqueues, wait queues, refcount, `rdma_lock_handler()`.

Integration role:
- Connects userspace librdmacm-style commands to kernel `rdma_cm_id` state machines.
- Converts kernel CM events into `rdma_ucm_event_resp` records delivered via `get_event` and `poll`.
- Supports fd migration (`ucma_migrate_id`) and multicast membership objects layered on top of CM contexts.

Risks:
- Concurrency is the core hazard: xarray visibility, `ctx->file` migration, delayed `close_work`, and handler locking must align or events can target stale file state.
- Many ABI handlers accept variable-sized legacy/newer inputs; truncation/compat paths (`reserved`, `ece`, old 32-bit event layout) are easy to regress.
- Cleanup paths are subtle: `XA_ZERO_ENTRY` marks hidden/destroying contexts; connect-request child contexts must be removed without leaking backlog or events.
- `ucma_close()` deliberately relies on release semantics instead of broad locking; changes here need careful event-handler reasoning.

Study notes:
- `ucma_destroy_private_ctx()` is the lifetime centerpiece; read it together with `ucma_close_id()`, `ucma_cleanup_ctx_events()`, and `ucma_event_handler()`.
- `ucma_accept()` shows why `ctx->uid` is set under `rdma_lock_handler()`: userspace visibility must be atomic with event generation.
- Query helpers split route/address/GID/service ABI shaping from CM operations; useful for understanding RDMA CM userspace object model.
