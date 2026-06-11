# Research: sources/bpf-next/drivers/infiniband/core/mad.c

Source group: `group-001967-5d00b52da0e9`
Grouped report: `Docs/researches/groups/group-001967-5d00b52da0e9_research.md`

## `sources/bpf-next/drivers/infiniband/core/mad.c`
- Purpose: core InfiniBand/OPA MAD transport layer for kernel RDMA. It owns MAD agent registration, per-port QP/CQ/PD setup, send/receive queueing, routing of incoming MADs to agents or device `process_mad`, direct-routed SMI handling, timeout/retry, and lifecycle hooks via `ib_client`.
- Important symbols/config:
  - Module params `send_queue_size` / `recv_queue_size` clamp queue depths at init.
  - Global registries: `ib_mad_clients` xarray keyed by high 24 bits of TID for response routing, and `ib_mad_port_list` for per-device/per-port state.
  - Exported API includes `ib_register_mad_agent`, `ib_unregister_mad_agent`, `ib_create_send_mad`, `ib_post_send_mad`, `ib_free_send_mad`, `ib_modify_mad`, `ib_response_mad`, `ib_is_mad_class_rmpp`, `ib_get_mad_data_offset`.
  - `ib_mad_send_wr_private` state machine is driven through `change_mad_state()` with `INIT/QUEUED/SEND_START/WAIT_RESP/EARLY_RESP/CANCELED/DONE`.
- Dependencies:
  - RDMA core verbs and capabilities (`ib_create_qp`, `ib_post_send/recv`, `ib_modify_qp`, `rdma_cap_*`, `rdma_query_ah`, `rdma_query_gid`, `ib_get_cached_lmc`).
  - Internal helpers from `mad_priv.h`, `mad_rmpp.h`, `smi.h`, `opa_smi.h`, `agent.h`, `core_priv.h`.
  - Security hooks via `ib_mad_agent_security_setup/cleanup`, `ib_mad_enforce_security`.
  - Tracepoints from `trace/events/ib_mad.h`.
- Integration role:
  - Acts as the glue between device driver MAD processing (`device->ops.process_mad`) and higher-level MAD consumers registered by class/method/OUI.
  - Initializes/tears down MAD infrastructure per RDMA device/port through `mad_client.add/remove`.
  - Cooperates with RMPP code: kernel RMPP agents are segmented/reassembled here but data-path specifics are delegated to `mad_rmpp.c`.
- Risks:
  - Heavy concurrency: port/global spinlocks, agent refcounts, delayed work, xarray lookup under RCU, and ordered workqueues must stay consistent.
  - Registration tables are manually maintained; vendor/OUI/class cleanup paths are subtle and easy to leak or corrupt.
  - Receive/send error handling mixes completion callbacks, retries, and QP state transitions; regressions can cause lost completions or stuck backlog.
  - Direct-routed SMP paths differ between IB and OPA and can complete locally without hitting wire, so behavior depends on device capabilities and MAD class/version.
- Study notes:
  - Read in order: agent registration/lookup, send buffer creation/posting, receive completion path, timeout/retry flow, port open/start/close.
  - The response matching key is not only TID; it also checks class and GID/LID symmetry, except for directed-route MADs.
  - Solicited flow control (`sol_fc_*`) is a separate throttle layer distinct from send queue occupancy.
