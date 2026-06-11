## `sources/bpf-next/net/smc/smc_core.c`
Purpose: central SMC transport lifecycle code for link groups (`smc_link_group`), links (`smc_link`), connections, buffer allocation/reuse, failover, teardown, and generic-netlink state dumps.

Important symbols/config:
- Global registries: `smc_lgr_list`, `lgr_cnt`, `lgrs_deleted`.
- Lifetime/cleanup: `smc_lgr_create`, `smc_lgr_free_work`, `__smc_lgr_terminate`, `smc_lgr_terminate_sched`, `smc_conn_free`.
- Connection registration: `smc_lgr_register_conn`, alert-token RB tree (`conns_all`), `smcr_lgr_conn_assign_link`.
- Buffer paths: `__smc_buf_create`, `smcr_buf_map_lgr`, `smcr_buf_reg_lgr`, `smc_buf_unuse`, `smc_rtoken_*`.
- Netlink dump helpers: `smc_nl_get_sys_info`, `smcr_nl_get_lgr`, `smcr_nl_get_link`, `smcd_nl_get_lgr`.

Dependencies/integration:
- Heavily orchestrates `smc_ib.*` for RDMA QP/PD/MR setup, `smc_llc.*` for link-control protocol, `smc_ism.*` for SMC-D DMB/VLAN/shutdown, `smc_wr.*` for WR rings, `smc_cdc.*` for cursor/CDC validation, and `smc_netlink.*` for observability.
- `smc_conn_create` decides reuse vs new link-group based on peer identity, VLAN, version, and capacity; this is the join point between handshake results (`smc_init_info`) and transport instantiation.

Risks:
- Concurrency is dense: spinlocks, rwlocks, rwsems, workqueues, tasklets, waitqueues, and refcounts interact; mistakes here would leak link groups or double-free links.
- Link failover (`smc_switch_conns`, `smcr_link_down`) mutates `conn->lnk` and send cursors mid-flight; correctness depends on `send_lock`, WR slot acquisition, and CDC validation.
- Buffer reuse keeps memory mapped across links and zeroes on release; registration/map error paths are complex and asymmetric between SMC-R and SMC-D.
- `smc_lgr_list.num` is incremented without visible locking in `smc_lgr_create`, so uniqueness relies on external serialization assumptions not shown here.

Study notes:
- Read in order: `smc_conn_create` -> `smc_lgr_create` -> `smcr_link_init` -> `smc_buf_create` -> teardown/failover paths.
- Track the two axes everywhere: SMC-R vs SMC-D, and v1 vs v2.

## `sources/bpf-next/net/smc/smc_core.h`
Purpose: shared transport data model and public core API for SMC connections, link groups, links, buffers, init metadata, and helpers.

Important symbols/config:
- Capacity constants: `SMC_RMBS_PER_LGR_MAX`, `SMC_CONN_PER_LGR_*`, `SMC_LINKS_PER_LGR_MAX`, `SMCR_MAX_SEND_WR_DEF`, `SMCR_MAX_RECV_WR_DEF`.
- Core structs: `smc_link`, `smc_buf_desc`, `smc_link_group`, `smc_init_info`, `smc_init_info_smcrv2`.
- State enums: `smc_lgr_role`, `smc_link_state`, `smc_lgr_type`, `smcr_buf_type`, `smc_llc_flowtype`.
- Inline helpers encode important invariants: `smc_lgr_find_conn`, `smc_conn_lgr_valid`, `smc_link_usable`, `smc_link_sendable`, `smc_link_active`, `smc_gid_be16_convert`.

Dependencies/integration:
- Includes both RDMA (`ib_verbs.h`) and SMC control headers, so it is the ABI surface binding core, IB, LLC, and CLC layers together.
- Public prototypes expose lifecycle, failover, buffer mapping, netlink dumps, and init/exit functions used across the subsystem.

Risks:
- `smc_link_group` is a large tagged union with transport-specific state mixed into a common lifetime object; reviewers need to verify every `is_smcd` branch.
- `smc_buf_desc` overlays SMC-R and SMC-D fields via union; incorrect path selection would corrupt ownership or DMA metadata.

Study notes:
- This header is the best map of subsystem responsibilities.
- The inline sendability distinction matters: `usable` permits receive-side use during activation, `sendable` additionally requires QP `IB_QPS_RTS`.

## `sources/bpf-next/net/smc/smc_diag.c`
Purpose: implements `SOCK_DIAG` dumping for AF_SMC sockets, exposing socket basics plus optional SMC transport internals.

Important symbols/config:
- `smc_diag_msg_common_fill` copies address/port/cookie data from the fallback CLC socket.
- `__smc_diag_dump` emits base `smc_diag_msg`, `SMC_DIAG_FALLBACK`, and optional `SMC_DIAG_CONNINFO`, `SMC_DIAG_LGRINFO`, `SMC_DIAG_DMBINFO`.
- `smc_diag_dump_proto` walks `prot->h.smc_hash->ht` for IPv4/IPv6 SMC proto tables.
- Registration via `sock_diag_register` in `smc_diag_init`.

Dependencies/integration:
- Depends on `smc_core.h` for link-group validity checks and formatting helpers, and on `smc_ism.h` for SMC-D GID extraction.
- Reads live socket state directly, so it is an observability layer over the in-kernel transport objects.

Risks:
- Dumps internal cursor/control fields verbatim; tooling interpreting them needs protocol knowledge.
- Hash walk is protected by `prot->h.smc_hash->lock`, but the dump reads nested transport objects that may change concurrently.

Study notes:
- Useful for mapping user-visible socket state to transport mode: fallback TCP vs SMC-R vs SMC-D.
- `SMC_DIAG_CONNINFO` is the richest per-connection snapshot in this subset.

## `sources/bpf-next/net/smc/smc_hs_bpf.c`
Purpose: registers a BPF `struct_ops` control surface for SMC handshake customization.

Important symbols/config:
- Global registry: `smc_hs_ctrl_list` guarded by `smc_hs_ctrl_list_lock` and RCU.
- Registration helpers: `smc_hs_ctrl_reg`, `smc_hs_ctrl_unreg`, `smc_hs_ctrl_find_by_name`.
- Default stub ops: `__smc_bpf_hs_ctrl` with permissive `syn_option` and `synack_option`.
- `bpf_smc_hs_ctrl_ops` defines `struct_ops` hooks, verifier ops, and member initialization rules.

Dependencies/integration:
- Uses BPF verifier/BTF infrastructure, not the transport fast path directly.
- `smc_hs_ctrl_find_by_name` is the lookup interface other SMC handshake code would call under `rcu_read_lock()`.

Risks:
- Registration forbids BPF links (`link` must be `NULL`), so only direct struct_ops attachment is supported here.
- Validation is intentionally narrow: only `name` and `flags` are initialized from userspace in `init_member`.

Study notes:
- This file is mainly subsystem plumbing for future handshake policy injection, not handshake logic itself.
- RCU lifetime rules are explicit and important.

## `sources/bpf-next/net/smc/smc_hs_bpf.h`
Purpose: public declaration for the handshake-control BPF hook layer.

Important symbols/config:
- `smc_hs_ctrl_find_by_name` lookup contract explicitly requires caller-held `rcu_read_lock()`.
- `bpf_smc_hs_ctrl_init()` is conditionally compiled behind `CONFIG_SMC_HS_CTRL_BPF`.

Dependencies/integration:
- Minimal header tying generic SMC code to optional BPF handshake control support through `net/smc.h`.

Risks:
- No unregister/exported mutation API here; callers only get lookup and init.
- The include guard name `__SMC_HS_CTRL` is nonstandard but functional.

Study notes:
- Small file, but its RCU precondition is easy to miss.

## `sources/bpf-next/net/smc/smc_ib.c`
Purpose: RDMA/InfiniBand integration layer for SMC-R: device discovery, port/GID selection, CQ/QP/PD/MR management, DMA mapping/sync, route lookup, and device netlink dumps.

Important symbols/config:
- Global device registry: `smc_ib_devices`; per-host identifier `local_systemid`.
- QP state transitions: `smc_ib_modify_qp_init`, `smc_ib_modify_qp_rtr`, `smc_ib_modify_qp_rts`, `smc_ib_modify_qp_error`.
- Device bring-up: `smc_ib_setup_per_ibdev`, `smc_ib_add_dev`, `smc_ib_remove_dev`, `smc_ib_global_event_handler`.
- GID/route selection: `smc_ib_determine_gid`, `smc_ib_find_route`, `smc_ib_gid_check`.
- DMA/MR helpers: `smc_ib_buf_map_sg`, `smc_ib_get_memory_region`, `smc_ib_sync_sg_for_{cpu,device}`.

Dependencies/integration:
- Called by `smc_core.c` during link creation and by LLC during alternate-link setup.
- Depends on `smc_wr.*` for CQ handlers and remembered QP state, and on `smc_pnet.*` for pnetid discovery.

Risks:
- Event handling is asynchronous and cross-layer: IB fatal/port/GID/QP events ultimately schedule SMC link teardown or add-link attempts.
- `smc_ib_determine_gid` mixes VLAN matching, GID type filtering, IPv4-mapped RoCEv2 logic, and route lookup; mis-selection here breaks connectivity in nontrivial ways.
- DMA/MR mapping assumes a single DMA address is required by protocol; the code rejects multi-entry mappings with `-EAGAIN`.

Study notes:
- Read device lifecycle first, then link setup helpers.
- `smc_ib_ready_link` is the key transition from allocated QP to receive-ready transport endpoint.

## `sources/bpf-next/net/smc/smc_ib.h`
Purpose: declarations and lightweight helpers for the RDMA device layer.

Important symbols/config:
- Limits: `SMC_MAX_PORTS`, `SMC_GID_SIZE`, `SMC_IB_MAX_SEND_SGE`.
- Structs: `smc_ib_devices`, `smc_ib_device`.
- Helpers: `smc_ib_gid_to_ipv4`, `smc_ib_net`.

Dependencies/integration:
- Exposes the RDMA-side state consumed by core and LLC code, including per-port pnetid, port state, CQ handles, and link counters.
- Public prototypes cover client registration, DMA mapping, PD/QP/MR operations, and device listing netlink dumps.

Risks:
- `smc_ib_device` aggregates both management-plane state and hot-path counters; locking expectations are external.
- `smc_ib_net()` reads RDMA netns through `read_pnet`, so callers must understand that this is the transport namespace anchor.

Study notes:
- Use this header to decode fields touched in `smc_link` initialization and failure paths.

## `sources/bpf-next/net/smc/smc_inet.c`
Purpose: registers the AF_INET/AF_INET6 socket protocol plumbing for `IPPROTO_SMC`.

Important symbols/config:
- `smc_inet_prot` and optional `smc_inet6_prot` define the `struct proto` instances with SMC hash tables and `sizeof(struct smc_sock)`/`sizeof(struct smc6_sock)`.
- `smc_inet_stream_ops` and `smc_inet6_stream_ops` wire standard socket ops to SMC implementations like `smc_connect`, `smc_sendmsg`, `smc_recvmsg`.
- `smc_inet_init_sock` initializes common SMC socket state and creates the companion CLC socket.

Dependencies/integration:
- Bridges the generic networking stack to SMC transport code in `smc.h`.
- Initialization order matters: protocol registration, then protosw registration, with mirrored cleanup on failure.

Risks:
- `smc_inet_init_sock` depends on `smc_create_clcsk`; failure leaves socket creation aborted at the protocol layer.
- IPv6 path has a custom wrapper struct to provide `ipv6_pinfo_offset`; size/layout changes would be delicate.

Study notes:
- This file is thin but defines how SMC becomes a first-class stream protocol in the kernel.

## `sources/bpf-next/net/smc/smc_inet.h`
Purpose: small public init/exit header for `IPPROTO_SMC` socket registration.

Important symbols/config:
- `smc_inet_init()`
- `smc_inet_exit()`

Dependencies/integration:
- Consumed by subsystem/module init code; no transport details here.

Risks:
- None beyond init ordering.

Study notes:
- Pure registration shim.

## `sources/bpf-next/net/smc/smc_ism.c`
Purpose: SMC-D backend for ISM/DIBS devices: device registration, DMB lifecycle, VLAN tracking, peer signaling, event/IRQ handling, and generic-netlink device dumps.

Important symbols/config:
- Global registry: `smcd_dev_list`, v2 capability flag `smc_ism_v2_capable`, system EID buffer `smc_ism_v2_system_eid`.
- DMB/VLAN APIs: `smc_ism_register_dmb`, `smc_ism_unregister_dmb`, `smc_ism_get_vlan`, `smc_ism_put_vlan`, `smc_ism_attach_dmb`, `smc_ism_detach_dmb`.
- Connection mapping for IRQ delivery: `smc_ism_set_conn`, `smc_ism_unset_conn`, `smcd_handle_irq`.
- DIBS client callbacks: `smcd_register_dev`, `smcd_unregister_dev`, `smcd_handle_event`.

Dependencies/integration:
- Provides the SMC-D half of buffer allocation and shutdown handling used from `smc_core.c`.
- Uses DIBS ops extensively; this file is the adapter between generic SMC concepts and ISM hardware semantics.

Risks:
- VLAN reference counting is manual and mixed with hardware add/del calls under spinlock.
- Event handling defers IRQ-originated device events into ordered workqueues, but connection IRQ delivery still depends on `smcd->conn[dmbno]` stability.
- The v2 system EID is architecture-specific; non-s390 currently gets zeroed data.

Study notes:
- Follow the DMB path: register/attach -> `smc_ism_set_conn` -> IRQ -> tasklet.
- Loopback/emulated ISM handling affects capability and peer-matching behavior.

## `sources/bpf-next/net/smc/smc_ism.h`
Purpose: declarations and helpers for the SMC-D/ISM layer.

Important symbols/config:
- Types: `smcd_dev_list`, `smc_ism_vlanid`, `smc_ism_seid`.
- Capability and lifecycle APIs: VLAN, DMB, shutdown, EID, init/exit, netlink.
- Inline helpers: `smc_ism_write`, `smc_ism_is_emulated`, `smc_ism_is_loopback`, `copy_to_smcdgid`, `copy_to_dibsgid`.

Dependencies/integration:
- Exposes the SMC-D adapter interface to core and diagnostic code.
- Encodes the fabric-ID convention for emulated ISM devices.

Risks:
- Byte-order conversion helpers are critical for peer identity matching and event signaling.
- `smc_ism_write` reduces device `move_data` semantics to `0`/negative status only.

Study notes:
- This header is the quickest reference for SMC-D-only branches seen throughout `smc_core.c`.

## `sources/bpf-next/net/smc/smc_llc.c`
Purpose: implements SMC-R Link Layer Control: LLC message formats, flow control, add/delete-link sequencing, rkey exchange, test-link keepalive, RX dispatch, and workqueue-based reconfiguration.

Important symbols/config:
- On-wire structs: `smc_llc_hdr`, `smc_llc_msg_*`, `union smc_llc_msg`; v2 extensions explicitly change message sizing and payload layout.
- Flow machinery: `smc_llc_flow_start`, `smc_llc_flow_initiate`, `smc_llc_flow_stop`, `smc_llc_wait`, `smc_llc_qentry`.
- Add/delete link orchestration: `smc_llc_cli_add_link`, `smc_llc_srv_add_link`, `smc_llc_send_delete_link`, `smc_llc_delete_asym_link`.
- Rkey handling: `smc_llc_do_confirm_rkey`, `smc_llc_do_delete_rkey`, remote handlers `smc_llc_rmt_conf_rkey` / `smc_llc_rmt_delete_rkey`.
- Health checking: `smc_llc_testlink_work`.

Dependencies/integration:
- Sits directly on top of `smc_wr` send/receive buffers and `smc_core` link-group state, and drives `smc_ib` QP progression for alternate links.
- It is the control-plane counterpart to data-path CDC/RDMA traffic.

Risks:
- The flow state machine is subtle: local and remote flows, delayed events, response shortcuts, and role-specific behavior all coexist.
- V1 vs V2 framing differs materially; some v2 paths use shared RX buffers and reinterpret payload past `SMC_WR_TX_SIZE`.
- Many error paths intentionally degrade to link delete or full LGR termination; misclassification here affects resilience.

Study notes:
- Read by protocol: enqueue/RX dispatch first, then add-link client/server sequences, then delete-link and rkey flows.
- `smc_llc_protocol_violation()` is the hard-stop path for unexpected messages.

## `sources/bpf-next/net/smc/smc_llc.h`
Purpose: public LLC constants, message-type IDs, helpers, and cross-file function declarations.

Important symbols/config:
- Timers and flags: `SMC_LLC_WAIT_FIRST_TIME`, `SMC_LLC_WAIT_TIME`, `SMC_LLC_TESTLINK_DEFAULT_TIME`, `SMC_LLC_FLAG_RESP`.
- Message types: `SMC_LLC_CONFIRM_LINK` through v2 variants like `SMC_LLC_REQ_ADD_LINK_V2`.
- Reason codes for delete-link requests/responses.
- Helper macros/inlines: `smc_link_downing`, `smc_llc_usable_link`, `smc_llc_set_termination_rsn`.

Dependencies/integration:
- Used widely by core and IB code to trigger or interpret reconfiguration and teardown.

Risks:
- `smc_link_downing` performs state transition via `cmpxchg`; callers rely on this side effect, not just the boolean result.
- Versioned message IDs are transport ABI constants and must stay aligned with RX registration in `smc_llc.c`.

Study notes:
- Treat this as the LLC control-plane ABI summary.

## `sources/bpf-next/net/smc/smc_netlink.c`
Purpose: registers the SMC generic-netlink family and binds command IDs to dump/doit handlers.

Important symbols/config:
- `smc_gen_nl_ops[]` maps commands for system info, link groups, devices, stats, UEID/SEID, and handshake-limitation controls.
- `smc_gen_nl_family` sets `SMC_GENL_FAMILY_NAME`, version, policy, `netnsok = true`, and reserved op range.
- `smc_gen_ueid_policy` validates UEID string payload length.

Dependencies/integration:
- Thin dispatcher over handlers implemented in `smc_core.c`, `smc_ib.c`, `smc_ism.c`, `smc_stats.*`, and CLC-related code.
- This is the main administrative/inspection userspace API for the subsystem in this subset.

Risks:
- Command surface includes admin-only mutators and unprivileged dumpers; policy correctness matters.
- `smc_gen_nl_policy` rejects unexpected attrs globally except where per-op policy overrides are supplied.

Study notes:
- Useful as an index of exposed management capabilities.

## `sources/bpf-next/net/smc/smc_netlink.h`
Purpose: shared generic-netlink declarations and dump-context layout.

Important symbols/config:
- `extern struct genl_family smc_gen_nl_family`
- `struct smc_nl_dmp_ctx { int pos[3]; }`
- `smc_nl_dmp_ctx()` accessor for `netlink_callback->ctx`

Dependencies/integration:
- Dump iterators across core, IB, and ISM reuse the `pos[]` slots for pagination state.

Risks:
- `pos[3]` is loosely structured; each dumper assigns its own meaning, so cross-file consistency is convention-based.

Study notes:
- Small header, but explains the pagination state seen in all dump handlers.

## `sources/bpf-next/net/smc/smc_netns.h`
Purpose: defines SMC per-network-namespace private data.

Important symbols/config:
- Global namespace key `smc_net_id`.
- `struct smc_net` contains `smc_pnettable` and `smc_pnetids_ndev`.

Dependencies/integration:
- This is the netns anchor for pnet configuration used elsewhere, though this subset only exposes the type.

Risks:
- No lifecycle code is shown here, so consumers must rely on unseen netns init/exit code.

Study notes:
- Minimal file; it tells you SMC namespaces primarily carry pnet mapping state.
