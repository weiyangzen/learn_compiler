## `sources/bpf-next/drivers/scsi/elx/efct/efct_xport.h`
Purpose: transport-facing header for the `efct` side of the driver. It defines control/status command enums, statistics payloads, and the main `struct efct_xport` that ties nodes, IO pools, pending IO bookkeeping, link state, and stats together.

Important symbols/configuration: `enum efct_xport_ctrl` and `enum efct_xport_status` define the control/status ABI for transport operations; `struct efct_xport_link_stats`, `struct efct_xport_host_stats`, `struct efct_xport_fcp_stats`, and `union efct_xport_stats_u` shape stats exchange; `struct efct_xport` stores requested WWNs, node table, IO-pending list with lock, atomic counters, configured link state, and a stats timer.

Dependencies/integration: depends on kernel primitives (`completion`, `atomic_t`, `spinlock_t`, `timer_list`, `list_head`) and on core driver objects like `struct efct`, `struct efc_node`, `struct efct_io_pool`. Prototypes show this layer sits above libefc/libtransport and below FC transport templates.

Risks/study notes: this header is state-heavy and concurrency-sensitive; pending IO list ownership is documented only in comments. The `...` varargs control API (`efct_xport_control`) hides type safety. Statistics layout looks ABI-like, so field order matters.

## `sources/bpf-next/drivers/scsi/elx/include/efc_common.h`
Purpose: minimal common definitions shared across the Broadcom EFC code, mainly DMA buffer description and logging helpers.

Important symbols/configuration: `struct efc_dma` wraps virtual pointer, original allocation pointer, DMA address, size/len, and owning `pci_dev`. Logging macros (`efc_log_crit/err/warn/info/debug`) route through `dev_*` on `efc->pci->dev`.

Dependencies/integration: only includes `<linux/pci.h>`. This is a foundational header included by `efclib.h` and `efc.h`.

Risks/study notes: the logging macros assume `efc->pci` is always valid. `struct efc_dma` is reused for coherent DMA and pool-backed buffers, so callers must understand which free path matches which allocator.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc.h`
Purpose: umbrella header for libefc internals. It pulls in the major submodules and adds a few shared constants and tracing macros.

Important symbols/configuration: `EFC_MAX_REMOTE_NODES`, `NODE_SPARAMS_SIZE`, deletion-reason enums for initiator/target teardown, `EFC_FC_ELS_DEFAULT_RETRIES`, and state-machine trace macros for domain/node/nport paths.

Dependencies/integration: includes `efclib.h` plus submodule headers for SM, commands, domain, nport, node, fabric, device, and ELS. It is the common include for `.c` files in this subset.

Risks/study notes: trace macros rely on local variables like `evt`, `node`, `domain`, `nport`; they are convenient but context-sensitive. `EFC_FC_ELS_DEFAULT_RETRIES` is duplicated here and in `efclib.h`.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_cmds.c`
Purpose: hardware-command bridge for allocating, attaching, detaching, and freeing nports, domains, and remote nodes via SLI4 mailbox/resource APIs.

Important symbols/configuration: key flows are `efc_cmd_nport_alloc/attach/free`, `efc_cmd_domain_alloc/attach/free`, and `efc_cmd_node_alloc/attach/detach`. Private helpers sequence mailbox callbacks, DMA service-parameter reads, and resource cleanup (`sli_resource_alloc/free`, `sli_cmd_*`, `issue_mbox_rqst`).

Dependencies/integration: depends on `sli4.h`, `efc_sm.h`, and callback hooks like `efc_nport_cb`, `efc_domain_cb`, `efc_remote_node_cb`. It is the low-level backend used by higher state machines in domain/nport/node code.

Risks/study notes: asynchronous mailbox completion drives state progression, so cleanup paths are critical. The code mixes immediate failure cleanup with deferred callbacks. `efc_cmd_nport_alloc()` has a contradictory comment on the `else if (!wwpn)` branch (“domain NULL and wwpn non-NULL”) versus actual condition; study behavior rather than comment. Resource lifecycle is split across several helpers, so leaks/double-free bugs would likely appear around failed INIT/READ_SPARM/REG/UNREG sequences.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_cmds.h`
Purpose: exported prototypes and one shared constant for the mailbox/resource command layer.

Important symbols/configuration: `EFC_SPARAM_DMA_SZ` is the service-parameter DMA size used by both nport and domain allocation flows. Function declarations cover nport/domain/node alloc/attach/free/detach.

Dependencies/integration: used by higher-level state machines and by `efc.h`.

Risks/study notes: this is a narrow API surface, but the small fixed DMA size is significant because callers assume it is sufficient for `READ_SPARM64` payloads.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_device.c`
Purpose: remote-device node state machine for ordinary discovered/login peers. It handles PLOGI/PRLI/LOGO/ADISC/FCP events, login sequencing, session registration, and shutdown.

Important symbols/configuration: major states include `__efc_d_init`, `__efc_d_wait_plogi_rsp`, `__efc_d_wait_domain_attach`, `__efc_d_wait_node_attach`, `__efc_d_port_logged_in`, `__efc_d_device_ready`, `__efc_d_device_gone`, and shutdown helpers/states. `efc_d_send_prli_rsp`, `efc_send_ls_acc_after_attach`, and `efc_process_prli_payload` are key helpers tying protocol payloads to node flags.

Dependencies/integration: consumes node/domain attach events from lower layers and invokes transport/backend hooks through `efc->tt.scsi_new_node` / `scsi_del_node`. It also uses ELS send helpers and node transition/event infrastructure.

Risks/study notes: this is heavily event-order dependent; many comments explicitly note queue-order races between WCQEs and RCQEs. Several states hold frames to serialize login/shutdown. Study the shutdown paths carefully: explicit and implicit LOGO are treated differently, and session-registration completion gates PRLI response transmission.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_device.h`
Purpose: declarations for the remote-device state machine and related helpers.

Important symbols/configuration: exposes state handlers and helpers such as `efc_node_init_device`, `efc_process_prli_payload`, `efc_d_send_prli_rsp`, and all `__efc_d_*` states.

Dependencies/integration: included by `efc.h`; consumed wherever node state transitions are initiated.

Risks/study notes: include guard name uses `__EFCT_DEVICE_H__`, which is slightly inconsistent with filename/module naming but harmless if unique. This header is mostly a map of the device-state surface.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_domain.c`
Purpose: domain object lifecycle and domain state machine. It creates/frees domains, handles “domain found/lost” events, drives domain alloc/attach/free, and dispatches incoming FC frames to nports/nodes.

Important symbols/configuration: `efc_domain_cb()` translates hardware-domain events into SM events; `__efc_domain_*` states cover init, wait-alloc, allocated, wait-attach, ready, wait-nports-free, wait-shutdown, and wait-domain-lost. Frame dispatch path is `efc_dispatch_frame()` → `efc_domain_dispatch_frame()` → `efc_node_dispatch_frame()`.

Dependencies/integration: depends on xarrays for `fc_id` lookup, node/nport allocators, command layer, and frame receive structures. It is the bridge between transport discovery state and per-node protocol handling.

Risks/study notes: frame hold/replay logic is central. The code intentionally queues frames when domain/nodes are not ready, then drains pending lists. `efc_domain_dispatch_frame()` takes/releases nport refs manually; that path is easy to get wrong. Domain teardown and “found while shutting down” handling use `pending_drec` and `req_domain_free`, which are worth tracing end-to-end.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_domain.h`
Purpose: exported interface for domain lifecycle, state handlers, and frame dispatch entry points.

Important symbols/configuration: prototypes for `efc_domain_alloc/free/attach/post_event`, all `__efc_domain_*` states, and `efc_domain_dispatch_frame` / `efc_node_dispatch_frame`.

Dependencies/integration: this is the public header for the domain module inside libefc.

Risks/study notes: small but structurally important; the presence of both public `efc_domain_attach()` and internal `__efc_domain_attach_internal()` signals that attach is state-machine driven, not a raw one-shot command.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_els.c`
Purpose: ELS/CT/BLS construction, send, completion, retry, and cleanup logic. It allocates per-request DMA buffers, formats FC payloads, and maps transport completions into node events.

Important symbols/configuration: `struct efc_els_io_req` lifecycle is managed by `efc_els_io_alloc[_size]`, `_efc_els_io_free`, `efc_els_io_cleanup`, and retry timer helpers. Protocol builders include `efc_send_plogi/flogi/fdisc/prli/logo/adisc/scr`, accept/reject responders, CT namespace requests (`rftid`, `rffid`, `gidpt`), and `efc_send_bls_acc`.

Dependencies/integration: uses `efc->tt.send_els/send_bls`, node counters (`els_req_cnt`, `els_cmpl_cnt`), DMA coherent allocations, and FC protocol structs from kernel headers. Callbacks post SM events back into nodes.

Risks/study notes: buffer ownership is subtle: request and response DMA are freed only when the ELS IO refcount drops. Retry behavior is limited to certain reject/local-reject cases. `efc_send_ct_rsp()` fills the response in `io.rsp.virt` but transmits based on the same `efc_disc_io` structure; study that path if debugging CT replies. The module is also sensitive to `node->els_io_enabled`.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_els.h`
Purpose: declarations for ELS/CT/BLS IO objects and all send helpers.

Important symbols/configuration: `EFC_ELS_IO_POOL_SZ`, `EFC_STATUS_INVALID`, `struct efc_els_io_req`, callback typedef `efc_hw_srrs_cb_t`, and the large exported surface for request/response builders.

Dependencies/integration: included through `efc.h` and backed by `efc_els.c`.

Risks/study notes: several declarations in this header are not implemented in the visible subset (`efc_send_prlo`, `efc_send_pdisc`, `efc_send_flogi_acc`, `efc_bls_send_acc_hdr`, `efc_bls_send_rjt_hdr`). That may be fine if defined elsewhere, but within this prompt it is an unresolved interface surface.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_fabric.c`
Purpose: fabric-related node state machines: FLOGI/FDISC, name server discovery, fabric controller SCR/RSCN handling, and point-to-point login arbitration.

Important symbols/configuration: fabric states include `__efc_fabric_init`, `__efc_fabric_flogi_wait_rsp`, `__efc_fabric_wait_domain_attach`, `__efc_fabric_idle`; name-server states include `__efc_ns_*`; p2p states include `__efc_p2p_*`. `efc_p2p_setup()` decides winner/IDs; `efc_process_gidpt_payload()` turns namespace results into node add/missing/refound events.

Dependencies/integration: depends on ELS send helpers, domain attach, node attach, topology notifications, and backend `enable_target_rscn()` policy. It drives discovery after domain bring-up.

Risks/study notes: this file encodes many topology-specific branches and transient-node roles. `efc_get_wwpn()` actually returns `fl_wwnn`, then `efc_rnode_is_winner()` compares that value as “remote_wwpn”; the naming mismatch is visible and worth scrutinizing. `efc_process_gidpt_payload()` mutates/reads namespace payloads and current node lists, so off-by-one or endian mistakes there would affect discovery churn.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_fabric.h`
Purpose: declarations for fabric, name-server, fabric-controller, and p2p state machines plus a few helpers.

Important symbols/configuration: exposes all `__efc_fabric_*`, `__efc_ns_*`, `__efc_fabctl_*`, and `__efc_p2p_*` handlers, plus `efc_p2p_setup()`, `efc_fabric_set_topology()`, and `efc_fabric_notify_topology()`.

Dependencies/integration: includes FC protocol headers and is pulled in by `efc.h`.

Risks/study notes: multiple prototypes are not matched by visible implementations in this subset (`__efc_fabric_domain_attach_wait`, `__efc_fabric_wait_nport_attach`, `__efc_ns_logo_wait_rsp`, `__efc_fabctl_wait_node_attach`, `__efc_p2p_domain_attach_wait`). Treat this header as broader than the shown implementation.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_node.c`
Purpose: core node object lifecycle, generic node state support, pending-frame handling, ELS cleanup/shutdown sequencing, and protocol-frame dispatch into node state machines.

Important symbols/configuration: `efc_node_alloc/free/find/attach`, `efc_node_post_event/transition`, `__efc_node_shutdown`, `__efc_node_wait_els_shutdown`, `__efc_node_wait_node_free`, `__efc_node_wait_ios_shutdown`, `__efc_node_common`, and receive helpers for ELS/CT/FCP. It also implements name extraction and display-name formatting.

Dependencies/integration: depends on command layer for RPI alloc/attach/free, DMA pools, xarrays on nports, and event posting from transport/ELS completion paths. This is the central object model under device/fabric/domain state machines.

Risks/study notes: two request validators, `efc_node_check_els_req()` and `efc_node_check_ns_req()`, are stubs returning `0` in the visible code; every caller currently skips real request-type validation. Shutdown handling deliberately preserves or reuses nodes for implicit/explicit LOGO cases. `efc_node_post_event()` manages recursion depth and deferred free, so it is critical for correctness.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_node.h`
Purpose: node-level declarations, inline helpers, enums, and prototypes.

Important symbols/configuration: pause flags (`EFC_NODEDB_PAUSE_*`), `MAX_ACC_REJECT_PAYLOAD`, `efc_node_evt_set()`, frame hold/accept helpers, `enum efc_node_enable` plus `efc_node_get_enable()`, and prototypes for lifecycle, dispatch, shutdown, and helper routines.

Dependencies/integration: included from `efc.h`; relies on `struct efc_node` definition in `efclib.h`.

Risks/study notes: this header is the best compact map of node behavior. `efc_node_evt_set()` tracks current/previous state/event strings for debugging, so state naming conventions matter for observability.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_nport.c`
Purpose: nport object lifecycle and nport state machines for physical ports and NPIV vports.

Important symbols/configuration: `efc_nport_alloc/free/find/attach`, vport helpers (`efc_vport_start`, `efc_nport_vport_new/del`, `efc_vport_create_spec`), and SM states `__efc_nport_allocated`, `__efc_nport_vport_init`, `__efc_nport_vport_wait_alloc`, `__efc_nport_vport_allocated`, `__efc_nport_attached`, `__efc_nport_wait_shutdown`, `__efc_nport_wait_port_free`.

Dependencies/integration: depends on domain ownership, node lookup xarrays, command layer, and fabric/device states for logout/shutdown. It also updates backend callbacks `tt.new_nport` / `tt.del_nport`.

Risks/study notes: `efc_nport_alloc()` forces `enable_ini = 0` when `domain->efc->enable_ini` is true; that is a visible behavioral surprise and may be intentional inversion or a bug. Shutdown behavior differs for vports because the FLOGI node may send LOGO to the fabric first. Reference management spans domain refs, node refs, vport-held refs, and transient frame processing.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_nport.h`
Purpose: exported interface for nport lookup/lifecycle and nport state handlers.

Important symbols/configuration: prototypes for `efc_nport_find/alloc/free/attach`, vport start, and all `__efc_nport_*` states.

Dependencies/integration: included by `efc.h` and used by domain/fabric code.

Risks/study notes: mostly declarative; useful for understanding the nport SM entry points and which states are expected to be externally reachable.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_sm.c`
Purpose: generic state-machine executor utilities used by domains, nports, and nodes.

Important symbols/configuration: `efc_sm_post_event()` dispatches directly to `ctx->current_state`; `efc_sm_transition()` issues EXIT/ENTER or REENTER; `efc_sm_event_name()` maps enum values via `EFC_SM_EVENT_NAME`.

Dependencies/integration: depends on `efc_sm.h` and is used pervasively across libefc.

Risks/study notes: the framework is intentionally minimal; no queueing, no deferred execution, no locking. Correctness therefore depends on callers serializing access with `efc->lock` or per-object rules.

## `sources/bpf-next/drivers/scsi/elx/libefc/efc_sm.h`
Purpose: state-machine event enum and framework declarations.

Important symbols/configuration: `enum efc_sm_event` defines the shared event vocabulary for common, domain, nport, login/ELS, node-presence, and backend-session events. `EFC_SM_EVENT_NAME` is the string table initializer.

Dependencies/integration: consumed by every SM-driven module and by trace/log helpers.

Risks/study notes: the event-name initializer does not visibly include entries for every enum member, notably some later events such as `EFC_EVT_GIDPT_DELAY_EXPIRED`, `EFC_EVT_NODE_ACTIVE_IO_LIST_EMPTY`, `EFC_EVT_NODE_SESS_REG_OK`, and `EFC_EVT_NODE_SESS_REG_FAIL`; unresolved entries would yield null strings from `efc_sm_event_name()`. `efc_sm_disable()` is declared here but not defined in the visible subset.

## `sources/bpf-next/drivers/scsi/elx/libefc/efclib.c`
Purpose: top-level libefc initialization/destruction and global pending-frame cleanup.

Important symbols/configuration: `efcport_init()` initializes locks/lists and allocates the node mempool, node DMA pool, and ELS IO mempool. `efcport_destroy()` purges pending frames and destroys those pools.

Dependencies/integration: depends on `efc` object fields from `efclib.h`, kernel mempool/DMA APIs, and the backend `hw_seq_free` callback.

Risks/study notes: error unwinding is incomplete in the visible code: failure after node pool/DMA pool creation does not fully tear down earlier allocations in every branch. This file documents the intended locking model for libefc: broad serialization via `efc->lock`, outside the I/O fast path.

## `sources/bpf-next/drivers/scsi/elx/libefc/efclib.h`
Purpose: master internal ABI for libefc. It defines nearly all core data structures, constants, callback templates, and exported library APIs.

Important symbols/configuration: key structs are `efc`, `efc_domain`, `efc_nport`, `efc_remote_node`, `efc_node`, `efc_vport`, `efc_disc_io`, `efc_hw_sequence`, and `libefc_function_template`. It also defines topology enums, shutdown reasons, LS_ACC modes, timeouts, service-parameter lengths, and discovery/transport callback APIs.

Dependencies/integration: includes FC protocol headers, `efc_common.h`, and `sli4.h`. Every other libefc source file depends on this contract.

Risks/study notes: this header is the architectural map of the subsystem. Many comments describe ownership and lifecycle rules; they are worth reading because implementation spans multiple state machines and callbacks. There are a few comment/name inconsistencies (`send_plogi_acc` vs `send_ls_acc`, “Assosiated”, etc.), but the main value is understanding how transport hooks, protocol state, and hardware identifiers are coupled.
