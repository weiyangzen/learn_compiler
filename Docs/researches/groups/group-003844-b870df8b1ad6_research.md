## `sources/bpf-next/include/rdma/rdmavt_qp.h`
- Purpose: core rdmavt queue-pair header defining QP/RQ/SRQ/SWQE/Ack data structures, send/receive state flags, QPN allocation metadata, and many inline helpers used by RDMA transport drivers.
- Important symbols: `struct rvt_qp` is the central state machine object; `struct rvt_swqe` and `struct rvt_krwq`/`struct rvt_rq` model variable-sized send/receive rings; `RVT_S_*`, `RVT_R_*`, and QP state flags encode transport progress, retry, wait, and flush conditions; `RVT_KDETH_*` and `RVT_AIP_*` define special QPN ranges for packet format interpretation.
- Dependencies/integration: built on `ib_verbs`, `rdma_vt`, `rdmavt_cq`, `rvt-abi`, and kernel timer/RCU/locking primitives; inline CQ helpers route completions through `rvt_cq_enter`; lookup helpers rely on `rvt_dev_info`, `rvt_ibport`, and hashed/RCU-protected QP tables.
- Risks: many fields are concurrency-sensitive and explicitly tied to lock order (`r_rq.lock` before `s_lock`) and memory-ordering (`smp_store_release`, `smp_mb__after_atomic`); `struct rvt_swqe` and receive WQE access depend on manual size arithmetic; UD work request layout is order-dependent (`wr` must be first).
- Study notes: focus on `rvt_qp_complete_swqe()`, `rvt_lookup_qpn()`, credit handling (`rvt_rc_credit_avail()`), timer helpers, and the send/receive ring indices (`s_head/s_tail/s_last`, `r_psn/r_ack_psn`) to understand the transport state machine.

## `sources/bpf-next/include/rdma/restrack.h`
- Purpose: lightweight API for tracking RDMA kernel/user-visible resources so they can be counted, looked up by ID, and exported via netlink.
- Important symbols: `enum rdma_restrack_type` enumerates tracked object classes; `struct rdma_restrack_entry` stores ownership, type, exported ID, lifetime (`kref`, `completion`), and opt-out state (`no_track`); `RESTRACK_DD` is an `xarray` mark for driver-specific details.
- Dependencies/integration: tied to `ib_device`, `xarray`, tasks/scheduler structs, completion/kref, and nldev/netlink helpers like `rdma_nl_put_driver_*`.
- Risks: users can suppress publication with `rdma_restrack_no_track()`, so consumers must not assume the DB is complete; lifetime is split between `valid`, reference counting, and completion, which is easy to misuse in destroy paths.
- Study notes: this file is API surface only; real behavior lives in the add/del/get/put implementations elsewhere. Track how drivers populate `task`, `kern_name`, `user`, and `id`.

## `sources/bpf-next/include/rdma/rw.h`
- Purpose: declares the generic RDMA READ/WRITE helper context used to map scatterlists/bvecs into work-request chains, optionally using MR registration or DMA IOVA mapping.
- Important symbols: `struct rdma_rw_ctx` is a tagged union with four execution modes: `single`, `map`, `iova`, and dynamically allocated `reg`; `nr_ops` counts data WRs; `type` selects the active union arm.
- Dependencies/integration: depends on verbs, CM, DMA mapping, SG/bvec APIs, and MR pools; exported helpers initialize, destroy, chain, and post WRs, and size QPs/MR pools via `rdma_rw_max_send_wr()`, `rdma_rw_init_qp()`, and `rdma_rw_init_mrs()`.
- Risks: callers must pair the correct init/destroy variant and preserve the original SG/bvec inputs for teardown; union mode mistakes would corrupt cleanup logic or WR emission.
- Study notes: inspect implementations of `rdma_rw_ctx_init*`, `rdma_rw_ctx_wrs()`, and `rdma_rw_ctx_post()` to see when the subsystem chooses direct SGEs versus temporary MR registration.

## `sources/bpf-next/include/rdma/signature.h`
- Purpose: defines RDMA signature offload metadata, centered on T10-DIF/T10-PI protection information.
- Important symbols: capability enums `ib_signature_prot_cap` and `ib_signature_guard_cap`; layout descriptors `struct ib_t10_dif_domain`, `struct ib_sig_domain`, and `struct ib_sig_attrs`; error reporting via `struct ib_sig_err` and `enum ib_sig_err_type`.
- Dependencies/integration: consumed by signature-aware data path APIs such as `rdma_rw_ctx_signature_init()` from `rw.h`.
- Risks: these structs are protocol-facing descriptors, so mismatched `meta_length`, `check_mask`, block guard type, or escape/remap flags can produce silent integrity mismatches rather than obvious transport failures.
- Study notes: the `check_mask` constants map directly onto the 8-byte PI layout; keep the guard/app-tag/ref-tag field layout in mind when reading hardware-driver code.

## `sources/bpf-next/include/rdma/tid_rdma_defs.h`
- Purpose: wire-format definitions for Intel TID RDMA request/response/data/ack headers and the corresponding opcode space.
- Important symbols: packed protocol structs like `tid_rdma_read_req`, `tid_rdma_write_resp`, and `tid_rdma_ack`; `IB_OPCODE_TID_RDMA` base plus derived opcode enum entries; work-request aliases `IB_WR_TID_RDMA_WRITE` and `IB_WR_TID_RDMA_READ`.
- Dependencies/integration: reuses `ib_pack.h` types like `struct ib_reth`; intended for low-level drivers that encode/decode these custom verbs packets.
- Risks: fields mix `__le32` and `__be32`, so endianness handling is easy to get wrong; reserved words imply strict ABI layout expectations.
- Study notes: this header is purely format/spec glue. The derived `IB_OPCODE(TID_RDMA, ...)` values matter when matching packet opcodes against generic verbs logic.

## `sources/bpf-next/include/rdma/uverbs_ioctl.h`
- Purpose: the main DSL and parsing interface for the modern RDMA userspace ioctl API, including attribute schemas, compressed API keys, parser result storage, and copy/get helpers.
- Important symbols: `struct uverbs_attr_spec`, `struct uverbs_attr_def`, `struct uverbs_method_def`, `struct uverbs_object_def`, and `struct uapi_definition`; key-building helpers like `uapi_key_obj()`, `uapi_key_ioctl_method()`, and `uapi_key_attr()` compress object/method/attr tuples into radix-tree keys.
- Dependencies/integration: sits on top of `uverbs_types.h`, `rdma_user_ioctl.h`, UAPI command headers, `ib_device_ops`, userspace copy helpers, and optional `CONFIG_INFINIBAND_USER_ACCESS`; many macros (`UVERBS_ATTR_*`, `DECLARE_UVERBS_*`, `UAPI_DEF_*`) are compile-time schema generators.
- Risks: attr ID ranges and namespace bits are tightly encoded; wrong IDs silently become `UVERBS_API_KEY_ERR`. Pointer attributes have nuanced size/zero-extension rules, and `copy_from_user` helpers assume prior validation. Many helpers degrade to `-EINVAL` when user-access support is off.
- Study notes: understand the three layers separately: schema declaration macros, radix-key encoding, and parsed attribute access (`uverbs_attr_get*`, `uverbs_copy_from*`, `uverbs_get_const*`). This header is central to how verbs methods are described.

## `sources/bpf-next/include/rdma/uverbs_named_ioctl.h`
- Purpose: convenience macro layer for defining named uverbs ioctl methods/objects with per-module symbol names.
- Important symbols: `UVERBS_METHOD`, `UVERBS_HANDLER`, `UVERBS_OBJECT` symbol builders; declaration helpers such as `DECLARE_UVERBS_NAMED_METHOD`, `DECLARE_UVERBS_NAMED_METHOD_DESTROY`, `DECLARE_UVERBS_NAMED_OBJECT`, and `ADD_UVERBS_ATTRIBUTES_SIMPLE`.
- Dependencies/integration: thin wrapper over `uverbs_ioctl.h`; requires `UVERBS_MODULE_NAME` to be defined before inclusion so symbols remain collision-free.
- Risks: this is heavy macro metaprogramming; symbol naming depends on include-time context and `__LINE__`, so debugging generated declarations can be awkward.
- Study notes: useful when reading driver code that registers named method tables; the actual ABI semantics still come from `uverbs_ioctl.h`.

## `sources/bpf-next/include/rdma/uverbs_std_types.h`
- Purpose: helper layer for common uverbs object operations: lookup, destroy, allocation, finalization, and flow-resource bookkeeping.
- Important symbols: `uobj_get_read/write/destroy`, `uobj_perform_destroy`, `uobj_alloc`, `uobj_put_*`, and `uobj_finalize_uobj_create`; `struct uverbs_api_object` holds resolved object type metadata; `struct ib_uflow_resources` and `struct ib_uflow_object` manage flow-related attached resources.
- Dependencies/integration: uses `uverbs_types.h`, `uverbs_ioctl.h`, `ib_user_ioctl_verbs.h`, and core uobject functions like `rdma_lookup_get_uobject()` and `rdma_alloc_begin_uobject()`.
- Risks: the macros enforce handle type expectations via compile-time checks, but lifetime is still manual; mixing read/write/destroy lookup modes or missing the finalize/abort step will break uobject state transitions.
- Study notes: this is the bridge between parsed ioctl attrs and concrete `ib_uobject` lifecycles. Follow `uobj_alloc()` and `uobj_finalize_uobj_create()` when studying object-creation handlers.

## `sources/bpf-next/include/rdma/uverbs_types.h`
- Purpose: defines the low-level object model behind uverbs: type classes, lookup modes, ufile state, and generic allocation/destruction operations.
- Important symbols: `enum rdma_lookup_mode`; `struct uverbs_obj_type_class` virtualizes alloc/lookup/destroy/remove/swap flows; `struct uverbs_obj_type`, `uverbs_obj_idr_type`, and `uverbs_obj_fd_type` specialize IDR- and FD-backed objects; `struct ib_uverbs_file` stores per-open-file context and uobject registries.
- Dependencies/integration: tied closely to `ib_uobject`, `ib_uverbs_file`, file operations, krefs, xarray/IDR-like storage, and remove reasons from the RDMA core.
- Risks: the documented valid call sequences matter; destroy mode is intentionally different from write mode, and misordering `alloc_begin/commit/abort` or `lookup_get/put` can leak handles or leave half-detached hardware objects.
- Study notes: this header explains the object-lifetime contract more than the implementation. Read its sequence comments carefully before looking at uverbs object handlers.

## `sources/bpf-next/include/rv/automata.h`
- Purpose: generic helper API for deterministic automata generated by `rvgen`/`dot2k`.
- Important symbols: name-mangling macros derive monitor-specific symbols from `MONITOR_NAME`; helpers `model_get_state_name()`, `model_get_event_name()`, `model_get_initial_state()`, `model_get_next_state()`, and `model_is_final_state()` expose the generated transition table.
- Dependencies/integration: assumes a generated model header has already defined `MONITOR_NAME`, enum types, transition tables, and `INVALID_STATE`.
- Risks: all correctness depends on generated arrays matching the enums; invalid enum values are handled defensively, but the API is otherwise thin.
- Study notes: this header is the shared runtime substrate for both deterministic (`da_monitor.h`) and hybrid (`ha_monitor.h`) monitors.

## `sources/bpf-next/include/rv/da_monitor.h`
- Purpose: reusable runtime for deterministic-automata monitors with several storage topologies: global, per-CPU, per-task, and per-object.
- Important symbols: `da_monitor_reset/start`, `da_event()`, `da_handle_event()`, `da_handle_start_event()`, `da_handle_start_run_event()`; storage-specific helpers selected by `RV_MON_TYPE`; hooks `da_monitor_event_hook`, `da_monitor_init_hook`, and `da_monitor_reset_hook` allow extension.
- Dependencies/integration: builds on `rv/automata.h`, `linux/rv.h`, task lists, per-CPU APIs, hash tables, RCU, and generated tracepoints named from `MONITOR_NAME`.
- Risks: behavior changes substantially with `RV_MON_TYPE`; per-object mode mixes RCU lookups, on-demand allocation, and optional `DA_SKIP_AUTO_ALLOC`. `da_event()` uses lockless CAS with bounded retries and resets the monitor on repeated races.
- Study notes: the header is effectively a template. First identify `RV_MON_TYPE`, then follow only the relevant branch. The hook mechanism is what hybrid automata reuse.

## `sources/bpf-next/include/rv/ha_monitor.h`
- Purpose: extends the deterministic monitor runtime to hybrid automata by adding environment variables, constraint checks, and optional timers.
- Important symbols: hook overrides map DA callbacks to HA handlers; environment helpers like `ha_get_clk_ns/jiffy`, `ha_reset_clk_*`, `ha_set_invariant_*`, `ha_invariant_passed_*`, and `ha_inv_to_guard()` manage clock-like env values; timer backends are selected by `HA_TIMER_TYPE`.
- Dependencies/integration: includes `rv/da_monitor.h` after redefining hooks, then adds timer, seq_buf, and optional reactor behavior. Requires monitor-specific implementations of `ha_get_env()` and `ha_verify_constraint()`.
- Risks: env storage has dual semantics (guard timestamp vs invariant expiration), and the comments explicitly warn about representation switching; timer behavior differs across wheel/hrtimer/none modes and across monitor topologies.
- Study notes: understand the env-store contract before reading generated HA models. `__ha_monitor_timer_callback()` is the timeout failure path equivalent to an invalid transition with `EVENT_NONE`.

## `sources/bpf-next/include/rv/instrumentation.h`
- Purpose: small helper macros for attaching and detaching RV monitor handlers to tracepoints.
- Important symbols: `rv_attach_trace_probe()` validates callback type and registers the tracepoint handler; `rv_detach_trace_probe()` unregisters it.
- Dependencies/integration: uses ftrace tracepoint registration APIs and expects `register_trace_<tp>`/`check_trace_callback_type_<tp>` symbols generated by tracepoint headers.
- Risks: attach failure only triggers `WARN_ONCE`; the macro does not propagate an error to the caller.
- Study notes: this is pure instrumentation glue; it is used directly by monitor headers like `ltl_monitor.h`.

## `sources/bpf-next/include/rv/ltl_monitor.h`
- Purpose: runtime template for per-task LTL monitors generated by `rvgen`, including task-slot allocation, atom updates, state validation, and tracepoint hookup.
- Important symbols: `ltl_monitor_slot`, `ltl_task_init()`, `ltl_atom_update()`, `ltl_validate()`, `ltl_illegal_state()`, and the `task_newtask` trace handler; generated helpers such as `ltl_atoms_fetch()`, `ltl_start()`, `rv_ltl_valid_state()`, and `ltl_possible_next_states()` are assumed.
- Dependencies/integration: depends on `linux/rv.h`, generated monitor-specific tracepoints, `rv/instrumentation.h`, and task/sched trace headers.
- Risks: this file assumes enough per-task monitor slots exist and mutates task-local state without extra locking, so its safety depends on the execution model of the generated monitor and tracepoints.
- Study notes: unlike the DA/HA templates, this hardcodes per-task storage and atom-based Buchi/LTL progression. Follow `ltl_task_init()` and `ltl_atom_update()` first.

## `sources/bpf-next/include/scsi/fc/fc_encaps.h`
- Purpose: Fibre Channel frame encapsulation definitions from RFC 3643.
- Important symbols: `struct fc_encaps_hdr` describes the encapsulation header with version, protocol, length/flags, timestamp, CRC, and SOF; SOF/EOF enums encode on-wire markers; helpers derive ACK requirements, normal SOF, class, and initial/non-initial status.
- Dependencies/integration: referenced by higher-level FC/FCoE framing code such as `fc_frame.h`.
- Risks: comments highlight unusual frame-length units and min/max calculations; the redundancy macros for SOF/EOF are protocol-specific and easy to mishandle if copied incorrectly.
- Study notes: pay attention to the distinction between FC class and SOF code, and to the frame length semantics including encapsulation words.

## `sources/bpf-next/include/scsi/fc/fc_fc2.h`
- Purpose: on-wire structures and status bits for Fibre Channel sequence and exchange status blocks.
- Important symbols: packed `struct fc_ssb` and `struct fc_esb`; `SSB_ST_*` and `ESB_ST_*` bit definitions capture active/abnormal/retransmit/error-policy state.
- Dependencies/integration: protocol metadata likely consumed by FC exchange/recovery logic in libfc or drivers.
- Risks: both structs are explicitly non-naturally aligned and size-sensitive (`FC_SSB_SIZE`, `FC_ESB_SIZE`), so direct casting/packing assumptions matter.
- Study notes: treat this as FC-FS wire ABI. The bitfields are more important than the accessors because no helpers are provided here.

## `sources/bpf-next/include/scsi/fc/fc_fcoe.h`
- Purpose: Fibre Channel over Ethernet encapsulation definitions, including headers, trailer, addressing, and FCoE LESB stats block.
- Important symbols: `FC_FCOE_OUI`, `FC_FCOE_FLOGI_MAC`, `struct fcoe_hdr`, `struct fcoe_crc_eof`, `struct fcoe_fc_els_lesb`, and `fc_fcoe_set_mac()`.
- Dependencies/integration: used by FCoE framing/sysfs/libfc layers; depends on FC SOF/EOF semantics from the FC headers.
- Risks: version and MAC encoding are simple bit/byte manipulations, so callers must preserve host/network layout correctly; trailer is packed and likely used in DMA-facing code.
- Study notes: the `FC_FCOE_ENCAPS_ID`/`DECAPS_ID` macros show how FC IDs map into MAC addresses.

## `sources/bpf-next/include/scsi/fc/fc_fcp.h`
- Purpose: Fibre Channel Protocol for SCSI definitions: command, transfer-ready, response, retransmission, and feature bits.
- Important symbols: `struct fcp_cmnd`/`fcp_cmnd32`, `struct fcp_txrdy`, `struct fcp_resp`, `struct fcp_resp_ext`, `struct fcp_srr`; flag sets for task attributes, task management, data direction, residual/status handling, and feature advertisement.
- Dependencies/integration: included broadly by `fc_frame.h`, `libfc.h`, and SCSI/FC transport code.
- Risks: multiple valid response layouts exist, including optional omission of the extension block per the comment; consumers must interpret `fr_flags` before assuming the extended residual/sense/response fields exist.
- Study notes: command/response layout and flag interpretation are central when reading libfc I/O completion code.

## `sources/bpf-next/include/scsi/fc/fc_fip.h`
- Purpose: Fibre Channel over Ethernet Initialization Protocol definitions for discovery, login services, control, VLAN discovery, and VN2VN.
- Important symbols: `struct fip_header`, descriptor base `struct fip_desc`, and descriptor variants (`fip_pri_desc`, `fip_mac_desc`, `fip_fab_desc`, `fip_vn_desc`, `fip_fka_desc`, etc.); opcode/subcode enums and flag enums define the protocol matrix.
- Dependencies/integration: relies on FC name-server feature structures and is used by FCoE control-plane code and sysfs-visible controller/FCF state.
- Risks: descriptor parsing is length-driven and packed, with critical vs non-critical type space split; comments tie semantics to specific T11 revisions, so exact field layout matters.
- Study notes: understand FIP as a descriptor protocol layered under one fixed header. The descriptor type enum is the main map for parsers.

## `sources/bpf-next/include/scsi/fc/fc_ms.h`
- Purpose: management-service / FDMI protocol definitions for registering and querying HBA and port attributes.
- Important symbols: FDMI request enum `fc_fdmi_req`, HBA and port attribute-type enums, fixed attribute lengths, and packed request payload structs such as `fc_fdmi_rhba`, `fc_fdmi_rpa`, and `fc_fdmi_dhba`.
- Dependencies/integration: included by libfc alongside other FC services headers.
- Risks: request payloads use variable-length packed attribute arrays (`fs_fdmi_attrs`, `fc_fdmi_attr_entry`), so producers/consumers must honor lengths exactly.
- Study notes: this header is best read as a catalog of FDMI attribute IDs and expected payload sizes for registration flows.

## `sources/bpf-next/include/scsi/fc_frame.h`
- Purpose: generic `fc_frame` transport container and helper API for FC/FCoE frame allocation, metadata access, header parsing, and framing utilities.
- Important symbols: `struct fc_frame` wraps `sk_buff`; `struct fcoe_rcv_info` lives in `skb->cb`; macros like `fr_hdr`, `fr_len`, `fr_sof`, `fr_eof`, `fr_dev`, and `fr_crc` expose metadata; helpers cover 24-bit host/network conversion, frame allocation/free, payload/header access, CRC check, and FC header filling.
- Dependencies/integration: depends on skbuff/scatterlist/SCSI headers plus FC framing headers; used as the common message object across libfc and FCoE paths.
- Risks: many helpers assume the payload/header is linear and sufficiently long; `skb->cb` storage size is asserted but still a hard ABI with lower layers. There is a local `ntoh24/hton24` definition that overlaps conceptually with other headers.
- Study notes: this is the practical framing layer for libfc. Understand how `fr_cb(fp)` overlays `skb->cb` and how `fc_fill_fc_hdr()` populates `struct fc_frame_header`.

## `sources/bpf-next/include/scsi/fcoe_sysfs.h`
- Purpose: sysfs-side object model for exposing FCoE controller and FCF state.
- Important symbols: callback vtable `struct fcoe_sysfs_function_template`; `struct fcoe_ctlr_device` tracks controller state, queues, mode, enabled state, and LESB counters; `struct fcoe_fcf_device` stores per-FCF fabric identity, timers, state, and addressing.
- Dependencies/integration: builds on generic device/sysfs infrastructure and `fc_fcoe.h`; exported add/delete/setup functions create controller/FCF devices.
- Risks: data ownership is split between generic structs and driver-private memory (`fcoe_ctlr_device_priv`, `priv`), so lifetime discipline matters; callbacks are mostly `void`, implying state must be updated in-place before sysfs reads.
- Study notes: useful for mapping userspace-visible FCoE controller state back to internal FIP/FCoE protocol data.

## `sources/bpf-next/include/scsi/iscsi_if.h`
- Purpose: shared user/kernel netlink ABI for iSCSI control-plane messaging, parameter exchange, CHAP/flashnode operations, path updates, and statistics.
- Important symbols: large `enum iscsi_uevent_e` for user->kernel and kernel->user messages; `struct iscsi_uevent` is the central tagged union; numerous parameter enums (`iscsi_param`, `iscsi_host_param`, `iscsi_net_param`, `iscsi_iface_param`, `iscsi_flashnode_param`) and stats structs (`iscsi_stats`, `iscsi_offload_host_stats`) define payload schemas.
- Dependencies/integration: layered on `iscsi_proto.h`, IPv4/IPv6 socket types, and the netlink control path used by `iscsid`/offload transports.
- Risks: the ABI is large and union-heavy; message interpretation depends entirely on `type`. Compatibility constraints are visible in comments, e.g. `iscsi_path` being appended after `iscsi_uevent` to avoid changing the main struct size.
- Study notes: separate transport-control events from parameter namespaces when reading this file; it mixes session/conn control, network config, discovery, boot/flashnode management, and stats.

## `sources/bpf-next/include/scsi/iscsi_proto.h`
- Purpose: protocol-level iSCSI RFC 3720 header and constant definitions for PDUs, opcodes, flags, serial-number arithmetic, and negotiated limits.
- Important symbols: generic `struct iscsi_hdr`; many concrete PDU structs (`iscsi_scsi_req`, `iscsi_scsi_rsp`, `iscsi_login_req/rsp`, `iscsi_logout/rsp`, `iscsi_data`, `iscsi_text`, `iscsi_tm`, etc.); serial arithmetic helpers `iscsi_sna_*`; opcode, flag, and status macros.
- Dependencies/integration: included by `iscsi_if.h` and transport/data-path code handling iSCSI framing.
- Risks: several fields are 24-bit or packed byte arrays, and there is another `ntoh24/hton24` macro family here; PDU interpretation is flag- and opcode-dependent, so partial parsing is error-prone.
- Study notes: this file is the wire ABI. Start with `struct iscsi_hdr`, opcode classes, and the login/data/scsi-command PDUs.

## `sources/bpf-next/include/scsi/iser.h`
- Purpose: minimal iSER wire-header definitions layered over iSCSI control PDUs.
- Important symbols: capability/usage flags (`ISER_ZBVA_NOT_SUP`, `ISER_SEND_W_INV_NOT_SUP`, etc.), control opcodes (`ISCSI_CTRL`, `ISER_HELLO`, `ISER_HELLORPLY`), `struct iser_cm_hdr`, and `struct iser_ctrl`.
- Dependencies/integration: complements `iscsi_proto.h` in RDMA-backed iSCSI transports.
- Risks: this header is tiny but wire-facing; the `iser_ctrl` header carries remote STag/VA pairs, so field interpretation errors are serious.
- Study notes: the key distinction is between the connection-management hello header and the per-PDU control header carrying RDMA read/write placement info.

## `sources/bpf-next/include/scsi/libfc.h`
- Purpose: main libfc public/internal header defining local-port, remote-port, exchange, discovery, and FCP I/O abstractions plus the driver callback template.
- Important symbols: `struct fc_lport`, `struct fc_rport_priv`, `struct fc_fcp_pkt`, `struct fc_seq`, `struct fc_exch`, `struct fc_disc`, and `struct libfc_function_template`; enums for local-port states, remote-port states, discovery events, and error codes shape libfc state machines.
- Dependencies/integration: pulls together SCSI transport FC APIs, FC protocol headers, `fc_frame.h`, workqueues/timers/refcounts, and lower-level driver hooks. The template exposes send, ELS/CT, DDP, exchange reset, discovery, and FCP callbacks.
- Risks: this header exposes many interacting state machines and callback contracts. Locking is explicit in several comments (`scsi_pkt_lock`, exchange lock), and structures like `fc_exch` mix reference counting, delayed timeouts, callbacks, and response concurrency bookkeeping.
- Study notes: read this in layers: `fc_lport` for topology/state, `fc_rport_priv` for login/discovery, `fc_fcp_pkt` for SCSI I/O, and `fc_exch`/`fc_seq` for transport sequencing. The function-template callbacks define the libfc/LLD boundary.
