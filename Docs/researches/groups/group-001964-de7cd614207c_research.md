## `sources/bpf-next/drivers/infiniband/core/agent.c`
- `Purpose:` Maintains per-port MAD responder agents for SMI/GSI and sends management responses back to requesters using address handles derived from received work completions.
- `Important symbols/configuration:` `struct ib_agent_port_private` stores up to two agents indexed by QP (`agent[0]` SMI, `agent[1]` GSI). Global registry is `ib_agent_port_list` under `ib_agent_port_list_lock`. `agent_send_response()` builds an AH via `ib_create_ah_from_wc()`, allocates a send MAD with `ib_create_send_mad()`, copies the response payload, and posts it. OPA handling truncates to `IB_MGMT_MAD_SIZE` if base version is not OPA.
- `Dependencies:` RDMA core MAD and AH helpers from `ib_mad`, device capability checks like `rdma_cap_ib_smi/cm/switch`, and internal headers `agent.h`, `smi.h`, `mad_priv.h`.
- `Integration role:` `ib_agent_port_open()`/`ib_agent_port_close()` are device-port lifecycle hooks that register/unregister send-only MAD agents; `agent_send_handler()` is the completion cleanup path for sent responses.
- `Risks and study notes:` `qpn` is used as an array index into `agent[2]`, so correctness depends on callers passing only supported queue numbers. Switches special-case port lookup with port `0` but still stamp outgoing WR `port_num`. Lifetime is list-based and manually synchronized; follow open/close call sites when studying teardown ordering.

## `sources/bpf-next/drivers/infiniband/core/agent.h`
- `Purpose:` Small internal header exposing the agent port lifecycle and response-send API.
- `Important symbols/configuration:` Declares `ib_agent_port_open()`, `ib_agent_port_close()`, and `agent_send_response(...)` with the full MAD/GRH/WC/device context needed to form a reply.
- `Dependencies:` Includes `<rdma/ib_mad.h>` and `<linux/err.h>` for RDMA MAD types and error-pointer conventions.
- `Integration role:` Used by other core InfiniBand code that needs to provision per-port MAD response agents or emit replies without depending on `agent.c` internals.
- `Risks and study notes:` No validation contract is documented here; semantics such as `qpn` indexing and OPA length adjustment are only apparent from `agent.c`.

## `sources/bpf-next/drivers/infiniband/core/cache.c`
- `Purpose:` Implements the InfiniBand/RDMA core cache for GIDs, P_Keys, subnet prefix, LMC, and cached port state, plus async cache refresh/event dispatch.
- `Important symbols/configuration:` `struct ib_gid_table` is the central per-port cache with `mutex lock` for writers and `rwlock` for entry/state reads. `struct ib_gid_table_entry` uses `kref`, delayed free work, `ib_gid_attr`, optional retained netdev storage, and explicit states `INVALID/VALID/PENDING_DEL`. Default GID slots are tracked in `default_gid_indices`. Exported helpers include `rdma_find_gid*`, `rdma_query_gid`, `rdma_get_gid_attr`, `rdma_put_gid_attr`, `ib_get_cached_pkey`, and `ib_dispatch_event`.
- `Dependencies:` Linux workqueues, RCU, netdevice/VLAN helpers, RDMA cache interfaces, and provider callbacks such as `device->ops.add_gid/del_gid/query_gid/query_pkey`. Uses global `ib_wq` for deferred entry deletion and cache update tasks.
- `Integration role:` Serves as the shared lookup/update substrate for upper RDMA code: CM path resolution, netdev-driven RoCE GID maintenance, user-visible gid-table queries, and security hooks (`ib_security_cache_change`). Device setup/cleanup flows are `ib_cache_setup_one()`, `ib_cache_cleanup_one()`, and `ib_cache_release_one()`.
- `Risks and study notes:` Concurrency is the hard part: writers need both `table->lock` and the write side of `rwlock`, readers may hold references that defer actual deletion, and netdev release is RCU-delayed. Zero GIDs are intentionally filtered from the software cache for many paths. Study `find_gid()`, `add_modify_gid()`, `del_gid()`, and `ib_cache_event_task()` together to understand duplicate detection, default-slot policy, and event sequencing.

## `sources/bpf-next/drivers/infiniband/core/cgroup.c`
- `Purpose:` Thin RDMA-cgroup bridge for registering devices and charging/uncharging RDMA resources.
- `Important symbols/configuration:` `ib_device_register_rdmacg()` sets `device->cg_device.name` and registers it. `ib_rdmacg_try_charge()` and `ib_rdmacg_uncharge()` wrap `rdmacg_try_charge()` / `rdmacg_uncharge()` for `struct ib_rdmacg_object`.
- `Dependencies:` `core_priv.h` for device definitions and the RDMA cgroup API exposed elsewhere.
- `Integration role:` Called during device lifetime and resource allocation paths so user-space RDMA usage participates in cgroup accounting.
- `Risks and study notes:` This file contains almost no policy; correctness depends on callers invoking register/unregister at the right points relative to user visibility and resource teardown, as noted in the function comments.

## `sources/bpf-next/drivers/infiniband/core/cm.c`
- `Purpose:` Full InfiniBand Connection Manager implementation: listener registration, request/reply exchanges, SIDR flows, disconnect/timewait handling, path migration support, QP attribute initialization, per-port MAD agent setup, and sysfs counters.
- `Important symbols/configuration:` Global `cm` singleton owns device list, `listen_service_table`, remote-ID/QPN/SIDR RB trees, `local_id_table` xarray, timewait list, random local-ID masking, and a dedicated ordered workqueue. Core runtime objects are `struct cm_device`, `cm_port`, `cm_id_private`, `cm_work`, and `cm_timewait_info`. State transitions are driven through `ib_cm_state`/`lap_state`, queued work, and send MAD callbacks. Per-message formatters/parsers (`cm_format_req/rep/rtu/rej/...`) serialize IB CM wire structures from `cm_msgs.h`.
- `Dependencies:` Linux RB trees, xarray, completion/refcount/workqueue primitives, RDMA MAD/AH/cache APIs, path-record helpers, tracing (`cm_trace.h`), and per-device client registration via `ib_client`. Uses two MAD agents per CM-capable port: one receive/send agent and one send-only reply agent.
- `Integration role:` This is the protocol engine between low-level MAD traffic and ULP-visible `ib_cm_id` callbacks. `cm_add_one()` registers CM MAD agents and sysfs counter groups on each CM-capable port; `cm_recv_handler()` translates inbound MADs into deferred `cm_work`; public APIs like `ib_create_cm_id()`, `ib_send_cm_req()`, `ib_send_cm_rep()`, `ib_send_cm_dreq()`, `ib_cm_notify()`, and `ib_cm_init_qp_attr()` are the external control surface.
- `Risks:` Extremely stateful and lock-sensitive. There are interacting lifetimes across `refcount`, xarray visibility, queued work, pending MAD sends, and timewait RB-tree entries. Duplicate/stale message handling depends on correct remote-ID/QPN tree maintenance. Error paths frequently change state and may schedule delayed cleanup; send completion errors can synthesize user callbacks. The `cm_migrate()` assignment `cm_id_priv->av = cm_id_priv->alt_av` is a shallow struct copy, so AV ownership/lifetime is worth close scrutiny.
- `Study notes:` Read in slices: `cm_alloc_id_priv()/cm_finalize_id()` for object lifetime, `cm_req_handler()/cm_rep_handler()/cm_rtu_handler()` for active connect flow, `cm_dreq_handler()/cm_drep_handler()/cm_enter_timewait()` for disconnect flow, then `cm_add_one()/cm_remove_one()` for port integration. The per-state `switch` blocks are the actual protocol contract.

## `sources/bpf-next/drivers/infiniband/core/cm_msgs.h`
- `Purpose:` Small CM wire-message helper header for QP-type encoding/decoding and shared constants.
- `Important symbols/configuration:` Defines `IB_CM_CLASS_VERSION` as `2`. `cm_req_get_qp_type()` maps request transport fields to `IB_QPT_RC`, `IB_QPT_UC`, or `IB_QPT_XRC_TGT`. `cm_req_set_qp_type()` writes the corresponding transport/extended transport bits, including XRC initiator encoding. `enum cm_msg_response` classifies whether an MRA/REJ refers to a REQ, REP, or other message. `cm_rep_get_qpn()` selects between `LOCAL_QPN` and `LOCAL_EE_CONTEXT_NUMBER` for XRC initiators.
- `Dependencies:` IBTA volume 1 chapter 12 definitions, MAD helpers, and public `ib_cm.h`.
- `Integration role:` Shared by `cm.c` to keep field-level encoding logic localized and consistent with CM message layouts.
- `Risks and study notes:` Only a subset of transport encodings is recognized here; unsupported values collapse to `0`. This header is a good starting point for understanding how wire-level CM fields map onto `enum ib_qp_type`.

## `sources/bpf-next/drivers/infiniband/core/cm_trace.c`
- `Purpose:` Tracepoint instantiation unit for CM tracing.
- `Important symbols/configuration:` Defines `CREATE_TRACE_POINTS` before including `cm_trace.h`, which causes the tracepoint definitions declared in the header to emit storage here.
- `Dependencies:` Includes `<rdma/rdma_cm.h>`, `cma_priv.h`, and `cm_trace.h`.
- `Integration role:` Required one-time compilation unit so the `TRACE_EVENT` declarations in `cm_trace.h` become real tracepoints usable by tracing/eBPF tooling.
- `Risks and study notes:` No runtime logic; the notable detail is naming mismatch in comments/header (`RDMA Connect Manager`) versus this file’s use in IB CM tracing infrastructure.

## `sources/bpf-next/drivers/infiniband/core/cm_trace.h`
- `Purpose:` Declares the CM tracepoint schema used by `cm.c` for protocol-state debugging and observability.
- `Important symbols/configuration:` Defines trace enums and string renderers for `ib_cm_state`, `ib_cm_lap_state`, and `ib_cm_rej_reason`. Event classes `icm_id_class`, `icm_local_class`, and `icm_remote_class` reduce boilerplate. Concrete events cover sends (`icm_send_req/rep/...`), rejects, state-machine errors, handler errors, and MAD send failures. `TRACE_INCLUDE_PATH` points at `../../drivers/infiniband/core`, and `TRACE_SYSTEM` is `ib_cma`.
- `Dependencies:` Linux tracepoint infrastructure, `rdma/ib_cm.h`, and `trace/misc/rdma.h` helpers like `rdma_show_ib_cm_event()` and `rdma_show_wc_status()`.
- `Integration role:` Supplies the trace hooks invoked throughout `cm.c`, especially on state transitions, duplicate/stale handling, and error branches.
- `Risks and study notes:` Trace ABI stability matters for tooling consumers. `TRACE_SYSTEM ib_cma` names the subsystem differently from the file/module naming, so trace users need to look for `ib_cma` events rather than `ib_cm`.
