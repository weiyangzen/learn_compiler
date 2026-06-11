## `sources/bpf-next/drivers/scsi/fnic/cq_enet_desc.h`
Defines 16-byte Ethernet completion queue descriptor layouts and decode helpers for FNIC receive/work-queue completions.

- Purpose: maps hardware CQ entries into software-visible fields for Ethernet TX completion (`struct cq_enet_wq_desc`) and RX completion (`struct cq_enet_rq_desc`).
- Important symbols: `CQ_ENET_RQ_DESC_*` masks/flags split packed `u16` fields into ingress-port, FCoE, SOP/EOP, RSS type/hash, checksum status, bytes-written, VLAN stripped, truncation, FCoE SOF/EOF, and L3/L4 protocol bits.
- Core helper: `cq_enet_rq_desc_dec()` converts little-endian packed fields with `le16_to_cpu`/`le32_to_cpu`, delegates common CQ decode to `cq_desc_dec()`, then conditionally interprets `checksum_fcoe` either as FCoE metadata or regular checksum.
- Dependencies: `cq_desc.h` for base CQ layout and `CQ_DESC_Q_NUM_BITS`; Linux endian helpers/types.
- Integration role: low-level ABI boundary between NIC/FNIC hardware completions and higher receive-path logic.
- Risks: bitfield interpretation is manual and tightly coupled to firmware format; the FCoE path mixes raw little-endian access and shifted field extraction, so any layout change would silently corrupt parsing.
- Study notes: treat this as hardware contract code; the meaning of `packet_error` is actually derived from `TRUNCATED`, not a generic error bit.

## `sources/bpf-next/drivers/scsi/fnic/cq_exch_desc.h`
Declares completion descriptors for exchange/FCP-specific queues plus decode helpers for exchange status, FCP receive completions, and SGL completions.

- Purpose: supports non-Ethernet FNIC completion formats used by FCoE exchange handling.
- Important symbols: `struct cq_exch_wq_desc`, `struct cq_fcp_rq_desc`, `struct cq_sgl_desc`; enums `cq_exch_status_types` and `cq_sgl_err_types`; masks such as `CQ_FCP_RQ_DESC_*` and `CQ_SGL_*`.
- Decode helpers: `cq_exch_wq_desc_dec()`, `cq_fcp_rq_desc_dec()`, `cq_sgl_desc_dec()` unpack completion bits, sequence markers, VLAN stripping, FC CRC/FCoE error bits, and SGL error state.
- Dependencies: `cq_desc.h` and the assumption that these structs are layout-compatible enough to cast to `struct cq_desc` for common fields.
- Integration role: feeds exchange completion status into upper FNIC/FCP logic, especially target/initiator data handling and SGL fault reporting.
- Risks: no endian conversion is used here for most scalar fields, unlike `cq_enet_desc.h`; that suggests hardware/native-endian assumptions and is worth checking if this code is ever reused on different endian architectures.
- Study notes: `cq_sgl_desc_dec()` explicitly “cheats” by treating `exchange_id` as the CQ completed index, so callers must understand that this is semantic reuse, not a generic CQ decode.

## `sources/bpf-next/drivers/scsi/fnic/fcpio.h`
Primary protocol/ABI header for host-driver to firmware communication, defining request/response opcodes, status codes, headers, message bodies, and fixed wire sizes.

- Purpose: formalizes the FCP I/O mailbox/message interface between FNIC host driver and firmware.
- Important symbols: `enum fcpio_type`, `enum fcpio_status`, `struct fcpio_tag`, `struct fcpio_header`, request/response payload structs, `struct fcpio_host_req` fixed at 128 bytes, `struct fcpio_fw_req` fixed at 64 bytes.
- Configuration/ABI details: explicit host exchange/sequence ID ranges, command sizes (`CDB_16`, `CDB_32`), LUN length, and message unions sized by `FCPIO_HOST_REQ_LEN`/`FCPIO_FW_REQ_LEN`.
- Helper routines: tag/header encode/decode helpers and `fcpio_color_enc/dec()` for the producer/consumer color bit; `fcpio_color_dec()` uses `rmb()` because hardware writes the color bit last.
- Dependencies: Linux Ethernet constants, memory barrier semantics, and upper-layer FNIC code that populates/scans these fixed layouts.
- Integration role: sits at the firmware boundary for SCSI initiator commands, target-mode exchanges, resets, FLOGI registration, echo, and lunmap operations.
- Risks: struct packing is implicit rather than asserted with `BUILD_BUG_ON`; layout drift would be catastrophic. Endianness is also largely “native field” style, so the expected CPU/firmware contract matters.
- Study notes: the unionized request objects are effectively a binary protocol schema. When tracing runtime behavior, follow `hdr.type`, `hdr.status`, and `tag` first.

## `sources/bpf-next/drivers/scsi/fnic/fdls_disc.c`
Large state-machine implementation for FNIC FDLS fabric discovery, target discovery, FDMI registration, OXID lifecycle, FC frame construction, timeout handling, and inbound frame dispatch.

- Purpose: drives the FCoE/Fibre Channel login and discovery workflow after link-up, including FLOGI, fabric PLOGI, namespace registration/query, GPN_FT target enumeration, per-target PLOGI/PRLI/ADISC, LOGO handling, and FDMI side flows.
- Important symbols/configuration: many `FDLS_*` states/flags are consumed from `fnic_fdls.h`; retry constants include `FDLS_FDMI_MAX_RETRY`, `FNIC_TPORT_MAX_NEXUS_RESTART`, `SCHEDULE_OXID_FREE_RETRY_TIME`; frame builders like `fdls_init_plogi_frame()`, `fdls_init_logo_frame()`, `fdls_init_fabric_abts_frame()`.
- OXID management: `fdls_alloc_oxid()`, `fdls_free_oxid()`, delayed reclaim via `fdls_schedule_oxid_free()`, reclaim work, and retry work for allocation failures. This is a key concurrency/resource subsystem.
- Timer/state machinery: separate fabric, per-target, and FDMI timers; callbacks retry original operations, escalate to ABTS, or schedule delayed OXID reclaim after abort timeout.
- Receive path: `fnic_fdls_validate_and_get_frame_type()` classifies frames by FC header bits and encoded OXID type; `fnic_fdls_recv_frame()` dispatches to precise handlers.
- Dependencies: `fnic.h`, `fdls_fc.h`, `fnic_fdls.h`, Linux timers/workqueues/lists/spinlocks, FC transport headers, firmware registration helpers like `fnic_fdls_register_portid()`, device helpers like `vnic_dev_add_addr()`.
- Integration role: central control plane for FNIC link establishment and remote-port lifecycle; it bridges raw FC/FCoE frames with SCSI transport registration and cleanup events.
- Risks: extremely stateful and lock-sensitive. Several paths drop frames on state/OXID mismatch by design, so debugging requires correlating `active_oxid_*`, timer flags, and current fabric/tport state. There are also many “send then always arm timer” paths even if transmit fails, which is intentional but easy to misread.
- Study notes: start with the happy path `fnic_fdls_disc_start()` -> `fnic_fdls_start_flogi()/start_plogi()` -> `fdls_process_*_rsp()` chain, then layer in timeout/ABTS recovery. The validation/demux function is the best entry point for understanding inbound control flow.

## `sources/bpf-next/drivers/scsi/fnic/fdls_fc.h`
Shared FC/FCoE helper header for FDLS code: constants, header field access macros, packed FC request/response wrappers, and protocol-size definitions.

- Purpose: provides the local FC framing vocabulary used by `fdls_disc.c` and FIP encapsulation code.
- Important symbols: frame-control constants (`FNIC_ELS_REQ_FCTL`, `FNIC_REQ_ABTS_FCTL`), login defaults (`FNIC_FC_B2B_CREDIT`, `FNIC_FC_B2B_RDF_SZ`), header setters/getters like `FNIC_STD_SET_S_ID`, `FNIC_STD_GET_OX_ID`, and validation helpers like `FNIC_FC_FRAME_TYPE_ELS`.
- Structs: thin `__packed` wrappers over kernel FC protocol structs, such as `fc_std_flogi`, `fc_std_els_prli`, `fc_std_rpn_id`, `fc_std_fdmi_rhba`, `fc_std_gpn_ft`, `fc_std_logo`.
- Dependencies: FC transport/UAPI headers (`fc_els.h`, `fc_fs.h`, `fc_ns.h`, `fc_gs.h`, `fc_ms.h`, `fc_fcoe.h`), min/max helpers, Ethernet headers.
- Integration role: isolates byte-level FC header manipulation so the main discovery code can build and parse frames with macros instead of raw offsets.
- Risks: macros operate on both struct values and pointers depending on callsite style; misuse is easy. The header relies on packed structs matching on-wire layout exactly.
- Study notes: understand the `FNIC_STD_SET_*` and `FNIC_FC_FRAME_*` macros before reading `fdls_disc.c`; they hide most of the header encoding/validation.

## `sources/bpf-next/drivers/scsi/fnic/fip.c`
Implements FIP-assisted discovery for VLAN selection, FCF discovery, FIP FLOGI, keep-alives, CVL handling, and timer-driven restart paths.

- Purpose: handles the Ethernet/FIP phase that precedes or complements FDLS fabric discovery when `usefip` is enabled.
- Important symbols/configuration: `FIP_FNIC_RESET_WAIT_COUNT`; state transitions through `iport->fip.state`; timers `retry_fip_timer`, `fcs_ka_timer`, `enode_ka_timer`, `vn_ka_timer`.
- Main flows: `fnic_fcoe_send_vlan_req()` discovers VLANs, `fnic_fcoe_start_fcf_discovery()` solicits FCF advertisements, `fnic_fcoe_start_flogi()` sends encapsulated FLOGI, `fnic_fcoe_process_flogi_resp()` programs MAC/port ID and hands off to `fnic_fdls_disc_start()`.
- Frame processing: `fdls_fip_recv_frame()` demuxes FIP op/subcode pairs to VLAN response, discovery advertisement, CVL, or FLOGI response handling.
- Dependencies: `fnic.h`, `fip.h`, FDLS frame allocation and OXID helpers, Ethernet helpers, timers/workqueues, `vnic_dev_add_addr()/del_addr()`.
- Integration role: front-end discovery/control path for FCoE over Ethernet; it selects the FCF and bootstrap identity that FDLS later uses for FC login and target discovery.
- Risks: VLAN response parsing only keeps the first VLAN descriptor encountered because of the `break`; that may be intentional prioritization or a limitation. CVL handling waits on reset completion in a loop, so reset sequencing is important.
- Study notes: track `iport->fip.state` and the selected FCF fields (`fcf_mac`, priority, keep-alive period). FIP and FDLS share OXID/frame infrastructure but run different protocol phases.

## `sources/bpf-next/drivers/scsi/fnic/fip.h`
Declares FIP state, VLAN bookkeeping, packed FIP frame layouts, constants, and public FIP function prototypes.

- Purpose: local schema and interface header for FNIC’s FIP control path.
- Important symbols: timeout/retry constants (`FCOE_CTLR_FIPVLAN_TOV`, `FCOE_CTLR_FCS_TOV`, `FCOE_CTLR_MAX_SOL`), descriptor-list lengths (`FIP_DISC_SOL_LEN`, `FIP_FLOGI_LEN`), enums `fdls_vlan_state` and `fdls_fip_state`.
- Structs: `fcoe_vlan` list entries plus packed FIP message wrappers such as `fip_vlan_req`, `fip_flogi`, `fip_flogi_rsp`, `fip_discovery`, `fip_disc_adv`, and keep-alive/CVL messages.
- Dependencies: `fdls_fc.h`, `fnic_fdls.h`, and kernel `fc_fip.h`.
- Integration role: shared contract between `fip.c` and the rest of FNIC for composing/parsing FIP Ethernet frames and tracking FIP discovery progress.
- Risks: packed message structs must stay aligned with FIP descriptor sizes declared in constants; any mismatch would break wire parsing.
- Study notes: the debug dump helper is conditionally compiled and useful when tracing FIP op/subcode traffic.

## `sources/bpf-next/drivers/scsi/fnic/fnic.h`
Top-level FNIC driver header defining device identity, driver-global constants, logging, core structs, state flags, and major function interfaces.

- Purpose: central private header for the FNIC driver, including the main `struct fnic`.
- Important symbols/configuration: driver identity/version, PCI IDs, I/O state bits, reset timeouts, queue sizing (`FNIC_WQ_COPY_MAX`, `FNIC_CQ_MAX`), logging masks, external globals such as `fnic_fdmi_support` and PC-RSCN handling controls.
- Key structs: `fnic_cmd_priv`, `fnic_frame_list`, `fnic_event`, `fnic_cpy_wq`, and especially `struct fnic`, which aggregates transport state, queues, timers, work items, pools, FIP data, and FDLS iport state.
- Dependencies: Linux interrupt/net/scsi/fc headers plus many local vNIC/FNIC headers including `fnic_fdls.h`.
- Integration role: ties together the firmware I/O path, frame-processing path, FDLS/FIP discovery, SCSI host integration, and driver management hooks.
- Risks: `struct fnic` is large and highly concurrent; many subsystems share `fnic_lock`, workqueues, timers, and pools. State is split across `fnic->state`, `iport.state`, `fabric.state`, and flag fields.
- Study notes: use this header as the map of ownership. When reading other files, identify which `struct fnic` fields they mutate and under which lock/context.

## `sources/bpf-next/drivers/scsi/fnic/fnic_attrs.c`
Small sysfs attribute implementation exposing FNIC driver state, version, and link status through the SCSI host device.

- Purpose: provides user-visible read-only attributes under the host device.
- Important symbols: `fnic_show_state()`, `fnic_show_drv_version()`, `fnic_show_link_state()`, `fnic_host_groups`.
- Dependencies: `fnic.h`, SCSI host private data layout (`shost_priv(class_to_shost(dev))`), sysfs helpers.
- Integration role: exports a minimal operational view of the driver without touching discovery logic directly.
- Risks: link status is inferred from `iport.state` being neither `INIT` nor `LINK_WAIT`; this is a coarse interpretation, not a hardware link register read.
- Study notes: useful for seeing how the driver stores its backpointer in `shost_priv`, which is reused elsewhere in host-facing integration.
