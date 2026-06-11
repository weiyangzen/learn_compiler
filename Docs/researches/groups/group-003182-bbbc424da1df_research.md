## `sources/bpf-next/drivers/scsi/bfa/bfa.h`
- Purpose: primary HAL-facing header for the BFA Fibre Channel adapter core. It defines request/response queue helpers, interrupt and MSI-X abstractions, IOCFC state/events, FAA request state, callback queue helpers, and the public attach/init/ISR/control API surface.
- Important symbols/config: `bfa_reqq_*` / `bfa_rspq_*` macros implement circular queue access over DMA-backed rings and MMIO doorbells; `BFA_REQQ_*` queue IDs collapse most control traffic onto queue `0` and reserve `1..3` for QoS IO; `struct bfa_hwif_s` is the chip-family vtable; `struct bfa_iocfc_s` is the central runtime object for queue pointers, DMA blocks, config buffers, callback bookkeeping, and hardware hooks.
- Dependencies: pulls in driver types and Linux-facing scaffolding from `bfad_drv.h`, common services/macros from `bfa_cs.h`, public service/config schemas from `bfa_defs_svc.h`, firmware interface message types from `bfi.h`, and IOC services from `bfa_ioc.h`.
- Integration role: every core/module implementation in this subset hangs off these definitions; the queue macros and register tables are the ABI boundary between host driver code and firmware/hardware queue layout.
- Risks: ring math assumes queue sizes are power-of-two because indices are wrapped with `& (size - 1)`; macros dereference DMA shadow pointers as raw `u32 *`; many helpers are macros with side effects; callback queue semantics (`once`, `pre_rmv`, status-vs-normal callback fields) are subtle and easy to misuse.
- Study notes: trace `struct bfa_iocfc_s` first, then the queue macros, then the public functions (`bfa_iocfc_attach/init/start/stop`, interrupt helpers, `bfa_attach`) to understand control flow.

## `sources/bpf-next/drivers/scsi/bfa/bfa_core.c`
- Purpose: implements the BFA core runtime: trace sink, common module attach helpers, IOCFC finite-state machine, interrupt handling, DMA memory claiming, firmware config exchange, submodule start/disable sequencing, completion queue processing, and a small FAA control path.
- Important symbols/config: `bfa_isrs[]` dispatches response queue messages by firmware message class; `bfa_mbox_isrs[]` dispatches mailbox classes; the IOCFC FSM states (`stopped`, `initing`, `dconf_read`, `init_cfg_wait`, `operational`, `failed`, etc.) govern attach/start/enable/disable behavior; defaults like `DEF_CFG_NUM_CQS`, `DEF_CFG_NUM_REQQ_ELEMS`, `DEF_CFG_NUM_RSPQ_ELEMS` define compiled-in resource sizing.
- Dependencies: uses the abstractions declared in `bfa.h` plus many submodule entry points from `bfa_modules.h`; register bit definitions come from `bfi_reg.h`; firmware mailbox/config structures come from the included BFI headers transitively.
- Integration role: this is the orchestration layer between IOC firmware bring-up, hardware interrupt plumbing, DMA queue provisioning, and higher BFA modules such as fcport, fcxp, rport, FCP, dconf, diag, flash, SFP, PHY, and FRU.
- Risks: queue and DMA setup is manual and alignment-sensitive; chip-family behavior forks in `bfa_iocfc_init_mem()` and interrupt code, so CT/CT2/CB regressions can diverge; `bfa_iocfc_cfgrsp()` only emits `IOCFC_E_CFG_DONE` when PBC/FAA-derived WWNs are populated in the visible code path, so completion depends on firmware response details; unhandled ISR classes call `WARN_ON(1)` and stop tracing.
- Study notes: read in this order: `bfa_iocfc_attach()`/`bfa_attach()`, the IOCFC FSM entry/state handlers, then `bfa_iocfc_send_cfg()` and `bfa_iocfc_cfgrsp()`, then the interrupt path (`bfa_intx`, `bfa_msix_*`, `bfa_isr_rspq/reqq`).

## `sources/bpf-next/drivers/scsi/bfa/bfa_cs.h`
- Purpose: common services header for tracing, queue utilities, generic state machine macros, wait-counter coordination, WWN/FCID formatting helpers, and 3-byte FC endianness conversion.
- Important symbols/config: `BFA_TRC_FILE`, `bfa_trc`, and `struct bfa_trc_mod_s` implement the in-memory trace ring; `bfa_q_*` macros wrap `list_head` for BFA’s queue idioms; `bfa_sm_*` and `bfa_fsm_*` macros define plain and entry-action state machines; `struct bfa_wc_s` provides fan-in synchronization.
- Dependencies: depends only on `bfad_drv.h` for base kernel/driver types and utilities.
- Integration role: this is the foundational utility layer reused by core, IOCFC state handling, callback queues, and protocol helpers across the BFA codebase.
- Risks: queue macros are lower-level than normal kernel list helpers and assume correct initialization discipline; `bfa_sm_fault()` logs and traces but does not stop execution; the trace timestamp macro is defined twice, with the first `ktime_get_ts64()` version winning in this file layout.
- Study notes: the FSM macros explain the style used throughout `bfa_core.c`; `bfa_hton3b()`/`bfa_ntoh3b()` matter for FC 24-bit IDs and frame-control fields.

## `sources/bpf-next/drivers/scsi/bfa/bfa_defs.h`
- Purpose: large public definition header for adapter manufacturing data, status codes, IOC/adapter attributes, AEN payloads, PCI/chip identification, boot configuration, ASIC block config, SFP EEPROM layout, flash partition metadata, diagnostic payloads, and PHY query/stat schemas.
- Important symbols/config: `enum bfa_status` is the central public status code space; `bfa_mfg_is_mezz()` / `bfa_asic_id_*()` classify hardware families; `struct bfa_adapter_attr_s`, `struct bfa_ioc_attr_s`, `struct bfa_mfg_block_s`, `struct bfa_flash_attr_s`, and the SFP structs are ABI-like payload carriers shared across layers.
- Dependencies: includes `bfa_fc.h` for FC wire/storage types and `bfad_drv.h` for kernel-facing base types.
- Integration role: this file defines much of the user/API-visible and firmware-data-visible schema used by IOC, port, diag, flash, PHY, and manufacturing/VPD code paths.
- Risks: many structs are `#pragma pack(1)` and contain bitfields or big-endian fields, so layout changes are high-risk; enum numeric values look externally significant; hardware-classification macros gate core behavior in `bfa_core.c`.
- Study notes: separate this file mentally into domains: manufacturing/PCI identity, IOC/adapter attrs, boot/flash config, transceiver/SFP layout, and diagnostics.

## `sources/bpf-next/drivers/scsi/bfa/bfa_defs_fcs.h`
- Purpose: FCS-layer schema header defining fabric/VF, local-port, virtual-port, remote-port, and ITNIM state/attribute/stat structures.
- Important symbols/config: `enum bfa_vf_state`, `enum bfa_lport_state`, `enum bfa_vport_state`, `enum bfa_rport_state`, and `enum bfa_itnim_state` define the major control-plane state spaces; `struct bfa_lport_cfg_s`, `struct bfa_lport_attr_s`, `struct bfa_rport_attr_s`, `struct bfa_vport_attr_s`, and stats structs are the main data carriers.
- Dependencies: builds on FC protocol/base types from `bfa_fc.h` and service-layer types from `bfa_defs_svc.h`.
- Integration role: provides the typed contract between lower HAL services and higher Fibre Channel services logic for discovery, NPIV/vports, remote-port tracking, and initiator-target nexus state.
- Risks: several state enums are API-visible and must stay stable; `BFA_FCS_VPORT_CREATED` and `BFA_FCS_VPORT_OFFLINE` share value `1`, so consumers must treat them as aliases, not distinct states; many stats structs are large and semantically version-sensitive.
- Study notes: focus first on `bfa_lport_cfg_s`/`bfa_lport_attr_s` and `bfa_rport_attr_s`; those explain what higher FCS code will need from login/discovery paths.

## `sources/bpf-next/drivers/scsi/bfa/bfa_defs_svc.h`
- Purpose: service-layer definitions for IOCFC configuration, interrupt coalescing, firmware statistics, QoS/BBCR attributes, port config/attrs/stats, LUN masking, CEE/DCBX data, AEN queue entries, and initiator IO profiling/statistics.
- Important symbols/config: `struct bfa_iocfc_cfg_s` and `struct bfa_iocfc_intr_attr_s` are the key IOCFC control schemas used directly by core code; `BFA_IOCFC_INTR_DELAY`, `BFA_IOCFC_INTR_LATENCY`, `BFA_IOCFC_PATHTOV_MAX`, and `BFA_IOCFC_QDEPTH_MAX` are notable tuning bounds/defaults; `struct bfa_port_attr_s` and `struct bfa_fw_stats_s` aggregate a large portion of runtime telemetry.
- Dependencies: includes `bfa_defs.h`, `bfa_fc.h`, and `bfi.h`.
- Integration role: this is the shared schema layer between the core IOCFC implementation, port/FCP/FCS services, and firmware message/config structures.
- Risks: mixes host-endian and `__be16`/packed fields heavily; `MAX_LUN_MASK_CFG` is defined twice with the same value in this file, which is harmless now but a maintenance hazard; many config/stat structs are effectively ABI contracts with firmware or management tooling.
- Study notes: map `bfa_iocfc_cfg_s` to how `bfa_core.c` uses it, then scan port/QoS/LUN-mask structs to see which runtime knobs and stats are surfaced upward.

## `sources/bpf-next/drivers/scsi/bfa/bfa_fc.h`
- Purpose: Fibre Channel protocol definition header covering on-wire frame headers, ELS/BLS payloads, CT/Name Server/FDMI payloads, FCP command/response formats, RNID/RPSC structures, symbolic-name/alpa helpers, and protocol constants.
- Important symbols/config: `struct fchs_s` is the core FC frame header; large sets of enums define ELS commands, CT opcodes, reason codes, classes of service, port speeds, and timeout defaults; structures such as `fc_logi_s`, `fc_prli_s`, `fc_adisc_s`, `fc_rrq_s`, `fcp_cmnd_s`, `fcp_resp_s`, and CT/FDMI request types are the wire-format building blocks.
- Dependencies: only depends on `bfad_drv.h` for base integer/kernel types.
- Integration role: this is the protocol ABI consumed by `bfa_fcbuild.c` and likely by login/discovery/exchange-management code elsewhere in the driver.
- Risks: extensive packed bitfields are endian-sensitive and must match FC specs exactly; many fields are 24-bit logical values encoded inside host words; duplicated RNID associated-type defines appear in the file and can confuse maintenance.
- Study notes: use this as a reference, not a narrative. For understanding behavior in this subset, prioritize `fchs_s`, ELS login/authentication structs, FCP command/response structs, and CT name-server request structs.

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcbuild.c`
- Purpose: frame-construction/parsing helper implementation for ELS, BLS, CT/name-server, FDMI, RNID, RPSC, and related FC control payloads.
- Important symbols/config: `fcbuild_init()` seeds reusable static templates (`fc_els_req_tmpl`, `fc_bls_rsp_tmpl`, `plogi_tmpl`, `prli_tmpl`, etc.); builder functions like `fc_plogi_build`, `fc_prli_build`, `fc_scr_build`, `fc_gidpn_build`, `fc_rftid_build`, `fc_rspnid_build`, and `fc_fdmi_reqhdr_build` synthesize outbound frames; parsers are intentionally narrow (`fc_plogi_parse`, `fc_prli_rsp_parse`, `fc_adisc_rsp_parse`).
- Dependencies: uses `bfa_fcbuild.h`, which in turn pulls in FC protocol and FCS role definitions.
- Integration role: this is a protocol serialization layer used by higher login/discovery/name-server code so those paths can populate spec-correct FC headers/payloads without duplicating wire-format logic.
- Risks: all template-based builders require `fcbuild_init()` to have run first; buffer sizing is caller-owned; parse functions validate only a subset of fields; `fc_adisc_rsp_parse()` ignores its `node_name` parameter and only compares `orig_port_name`; `fc_prli_acc_build()` accepts a `role` parameter but does not use it in the visible implementation.
- Study notes: compare each builder with the corresponding struct in `bfa_fc.h`; the static templates make the common FC header defaults easy to audit.

## `sources/bpf-next/drivers/scsi/bfa/bfa_fcbuild.h`
- Purpose: public interface for the FC frame builder/parser helpers, plus a few small utility macros and FC-speed conversion helpers.
- Important symbols/config: `wwn_is_equal`, `fc_roundup`, `fc_get_ctresp_pyld_len()`, `fc_rpsc_operspeed_to_bfa_speed()`, `fc_bfa_speed_to_rpsc_operspeed()`, and `enum fc_parse_status`; it declares the builder surface exported from `bfa_fcbuild.c`.
- Dependencies: includes `bfad_drv.h`, `bfa_fc.h`, and `bfa_defs_fcs.h`.
- Integration role: this header is the contract higher FCS/login/discovery code will include to build FC link-service and management frames.
- Risks: `fc_get_ctresp_pyld_len()` assumes the caller already validated `resp_len >= sizeof(struct ct_hdr_s)`; `wwn_is_equal` relies on raw memory equality of `wwn_t`; the header advertises a broader builder surface than is visible in this subset, so callers depend on external implementations beyond the shown file.
- Study notes: the speed-conversion helpers are a good bridge between protocol-level RPSC values and driver-level `enum bfa_port_speed`; the `fc_parse_status` enum is richer than the simple success/failure checks used by the visible parsers.
