## `sources/bpf-next/drivers/scsi/bfa/bfad_attr.c`
Purpose: exposes the driver’s Fibre Channel transport attributes and sysfs host/vport attributes to the SCSI/FC midlayer. It is the control-plane glue between `struct Scsi_Host` / `struct fc_vport` objects and the lower `bfa_*` / `bfa_fcs_*` state.

Important symbols/configuration: `bfad_im_fc_function_template` and `bfad_im_vport_fc_function_template` define the FC transport callbacks. Host/target getters translate driver state into FC transport fields (`fc_host_*`, `fc_starget_*`). Sysfs attributes are grouped in `bfad_im_host_groups` and `bfad_im_vport_groups`; exposed strings include serial/model/firmware/driver versions and discovered-port count.

Dependencies: relies on `bfad_drv.h`/`bfad_im.h` types (`bfad_s`, `bfad_im_port_s`, `bfad_itnim_s`) plus FC transport macros from the SCSI FC stack. Nearly every dynamic read goes through `bfa_fcs_*`, `bfa_fcport_*`, or `bfa_port_*`, often under `bfad->bfad_lock`. Completion-based async HAL calls appear in stats collection/reset and host LIP issuance.

Integration role: this file is where userspace-facing FC transport state is materialized. Vport lifecycle hooks (`bfad_im_vport_create/delete/disable/set_symbolic_name`) connect FC transport NPIV operations to internal vport objects and SCSI host allocation/free paths. `bfad_im_set_rport_loss_tmo()` also bridges stack policy to firmware path timeout behavior.

Risks: several operations block waiting for completions after issuing HAL commands; caller context matters. `bfad_im_vport_create()` uses `strcpy()` into firmware config storage and has a likely free variable/reference bug around `supported_fc4s` rather than port-scoped capability. Shared `bfad->link_stats` is reused for `get_stats`, so concurrent callers can observe overwritten data. Attribute getters frequently assume `hostdata[0]` and object relationships are intact.

Study notes: track the repeated object walk `Scsi_Host -> hostdata[0] -> bfad_im_port_s -> bfad_s/bfad_port_s`. The FC transport templates are the key exported ABI surface. Compare base-port and vport templates: the vport variant omits BSG/LIP/vport-management callbacks.

## `sources/bpf-next/drivers/scsi/bfa/bfad_bsg.c`
Purpose: implements FC BSG handling for this driver, covering vendor-private ioctl-style commands plus FC ELS/CT passthrough.

Important symbols/configuration: `bfad_iocmd_handler()` is the central dispatcher from numeric `IOCMD_*` values to hundreds of small command handlers. `bfad_im_bsg_vendor_request()` handles `FC_BSG_HST_VENDOR`; `bfad_im_bsg_els_ct_request()` handles `FC_BSG_HST_ELS_NOLOGIN`, `FC_BSG_RPT_ELS`, `FC_BSG_HST_CT`, and `FC_BSG_RPT_CT`. The FCXP helpers (`bfad_fcxp_map_sg`, `bfad_fcxp_bsg_send`, callback SG accessors, `bfad_send_fcpt_cb`) build DMA-backed request/response buffers for firmware transport.

Dependencies: tightly coupled to `bfad_bsg.h` request/reply structs, `bfad_drv.h` driver state, and lower HAL/FCS services (`bfa_ioc*`, `bfa_fcport*`, `bfa_fcs_*`, `bfa_flash_*`, `bfa_diag_*`, `bfa_phy_*`, `bfa_fcpim_*`, etc.). Many commands follow the same pattern: hold `bfad_lock`, start async HAL operation with `bfad_hcb_comp`, drop lock, wait for `completion`.

Integration role: this is the main privileged management/control entry point from userspace into the adapter, spanning IOC state, port config, stats, flash/FRU access, diagnostics, QoS/trunking, NPIV/VF/rport inspection, lunmask/throttle policy, and firmware debug extraction. It also adapts FC transport passthrough into the internal FCXP transport path.

Risks: command surface is very large and stateful; auditing must focus on payload length validation, completion waits, and lock/async sequencing. Some handlers return `0` even when they set failure status in the payload, so caller correctness depends on inspecting embedded `status`. The vendor request path allocates a single linear buffer sized from request payload and copies raw SG payload in/out; mismatches between request and reply payload sizes could truncate data. `bfad_im_bsg_els_ct_request()` copies control structures through userspace pointers embedded after the BSG request header, which is easy to misuse. Several operations expose flash, PHY, and register-adjacent functionality and are effectively privileged device-management ABIs.

Study notes: the file is easier to follow by grouping handlers into domains: IOC/port, FCS objects, diagnostics/flash/PHY, QoS/trunk/lunmask, and passthrough. The repeated “init completion -> lock -> start HAL op -> unlock -> wait” pattern is central. `bfad_reset_sdev_bflags()` and lunmask helpers are notable because they also mutate SCSI midlayer scanning behavior, not just adapter firmware state.

## `sources/bpf-next/drivers/scsi/bfa/bfad_bsg.h`
Purpose: defines the vendor BSG ABI for the driver: command numbers, payload structs, passthrough control blocks, and a simple payload-size validator macro.

Important symbols/configuration: the `IOCMD_*` enum is the stable command namespace consumed by `bfad_iocmd_handler()`. Each operation has a matching packed or fixed-layout struct such as `bfa_bsg_ioc_info_s`, `bfa_bsg_port_attr_s`, `bfa_bsg_flash_s`, `bfa_bsg_diag_*`, `bfa_bsg_fcpim_lunmask_*`, and `bfa_bsg_fcpt_s`. `struct bfa_bsg_data` is `#pragma pack(1)` and carries a userspace pointer plus payload length for ELS/CT passthrough. `bfad_chk_iocmd_sz()` enforces exact payload size equality.

Dependencies: imports public-ish internal BFA definitions from `bfa_defs.h` and `bfa_defs_fcs.h`, plus types from the kernel SCSI/FC world indirectly through included headers. Many struct members embed other service-level structs, so this header mirrors lower-layer ABI and layout assumptions.

Integration role: this header is the contract between userspace BSG clients and `bfad_bsg.c`. It also indirectly constrains compatibility because struct layouts, enum ordering, and exact-size checks must stay stable.

Risks: enum values are positional, so reordering would break userspace compatibility. Many structs include pointers (`buf_ptr`, `payload`) or large inline buffers; correctness depends on the C side ignoring stale pointer fields and using actual SG payloads/linear copies. `bfad_chk_iocmd_sz()` accepts only exact sizes, making forward/backward extensibility brittle. `#pragma pack(1)` around `bfa_bsg_data` creates strict layout dependence.

Study notes: treat this as ABI, not just an internal header. The fastest way to understand a command is: `IOCMD_*` here -> matching `bfad_iocmd_*` handler in `bfad_bsg.c`. The command families roughly mirror hardware service modules named in other BFA headers.

## `sources/bpf-next/drivers/scsi/bfa/bfad_debugfs.c`
Purpose: provides debugfs files for per-adapter trace dumps and direct register access.

Important symbols/configuration: supported files are declared in `bfad_debugfs_files[]`: `drvtrc`, `fwtrc`, `fwsave`, `regrd`, and `regwr`. `bfad_debugfs_init()` creates `/sys/kernel/debug/bfa/pci_dev:<pci_name>/...`; `bfad_debugfs_exit()` tears it down. `bfad_reg_offset_check()` enforces address-range rules before register reads/writes. `bfa_debugfs_enable` gates feature creation.

Dependencies: depends on debugfs, vmalloc, PCI BAR access, and the driver lock. Trace collection uses lower helpers `bfa_ioc_debug_fwtrc()` and `bfa_ioc_debug_fwsave()`. Register access uses `bfa_ioc_bar0()`, `readl()`, and `writel()`.

Integration role: this is a low-level operator/developer interface outside sysfs/BSG. It exposes in-memory trace modules directly and lets privileged users inspect or mutate chip registers for diagnosis.

Risks: `regwr` is raw MMIO mutation exposed through debugfs, so misuse can destabilize hardware/driver state. `regrd` stores a transient buffer in `bfad->regdata`; that state is shared at adapter scope, not per-open reader. Parsing uses `sscanf()` on user-provided `addr:len` or `addr:val` strings and relies on range masking/checking for safety. The root dentry and port-count handling are global and simple; lifetime issues would matter if multiple adapters churn quickly.

Study notes: the file separates open-time snapshot producers (`fwtrc`, `fwsave`) from streaming readers (`simple_read_from_buffer`). Address validation logic is specific to Crossbow/Catapult register space layout and worth reading with `bfa_ioc_devid()` semantics in mind.

## `sources/bpf-next/drivers/scsi/bfa/bfad_drv.h`
Purpose: core driver-private header defining adapter, port, vport, FCXP, and support structures, global tunables, flags, and key function prototypes.

Important symbols/configuration: `struct bfad_s` is the anchor object for a PCI function and carries HAL/FCS state (`bfa`, `bfa_fcs`), locks, completions, naming, stats, debugfs state, AEN queues, and port/vport lists. `struct bfad_port_s`, `struct bfad_vport_s`, `struct bfad_vf_s`, `struct bfad_fcxp`, and `struct bfad_hal_comp` are the main per-object wrappers. Module/global configuration includes queue depth and I/O sizing defaults (`BFAD_LUN_QUEUE_DEPTH`, `BFAD_IO_MAX_SGE`, `BFAD_MAX_SECTORS`) plus numerous `extern` tunables such as `supported_fc4s`, `max_xfer_size`, and `bfa_debugfs_enable`.

Dependencies: pulls in kernel PCI/SCSI/FC headers and BFA subsystem headers (`bfa_modules.h`, `bfa_fcs.h`, `bfa_plog.h`, `bfa_cs.h`). Many later source files depend on these typedefs and externs.

Integration role: this header defines the internal object model and shared state used across probe, transport, BSG, debugfs, interrupt, and FCS callback code. It is effectively the driver’s internal “platform” header.

Risks: `bfad_flags` and `port->flags` are bitfields with overlapping symbolic names (`BFAD_PORT_DELETE` shares value `0x1` but is for port flags, not adapter flags), so context matters. Many members are shared mutable state guarded by `bfad_lock`, but the header itself does not encode locking rules. Large structs with embedded subsystem objects make lifetime ownership nontrivial.

Study notes: understanding `struct bfad_s` and the object path from adapter -> port -> im_port -> SCSI host/rport is prerequisite for reading the rest of the subset. The extern globals suggest substantial module-parameter-driven behavior outside this prompt.

## `sources/bpf-next/drivers/scsi/bfa/bfad_im.c`
Purpose: implements the initiator-mode SCSI shim: SCSI host template callbacks, I/T nexus lifecycle bridging, command submission/completion, workqueue-backed transport object updates, and IM module bootstrap/teardown.

Important symbols/configuration: SCSI entry points live in `bfad_im_scsi_host_template` / `bfad_im_vport_template`. Completion callbacks from lower layers include `bfa_cb_ioim_done()`, `bfa_cb_ioim_good_comp()`, `bfa_cb_ioim_abort()`, and `bfa_cb_tskim_done()`. ITNIM lifecycle is bridged through `bfa_fcb_itnim_alloc/free/online/offline()` and processed asynchronously in `bfad_im_itnim_work_handler()`. Host allocation and module setup go through `bfad_im_scsi_host_alloc()`, `bfad_im_module_init()`, and `bfad_im_probe()`.

Dependencies: built on `bfad_drv.h`, `bfad_im.h`, kernel SCSI/FC transport APIs, IDR management, workqueues, and many BFA HAL/FCS helpers (`bfa_ioim_*`, `bfa_tskim_*`, `bfa_fcs_itnim_*`, `fc_remote_port_*`, etc.).

Integration role: this file is the data path and most of the midlayer integration. It creates SCSI hosts, maps FC remote ports to SCSI targets, queues commands into hardware, handles error recovery (abort/LUN reset/target reset), manages queue-depth adaptation, and posts vendor AENs via FC transport.

Risks: error-handling paths are subtle. `bfad_im_abort_handler()` actively polls until `host_scribble` changes, then calls `scsi_done(cmnd)` itself, which is delicate because completion ownership is otherwise callback-driven. `bfad_im_queuecommand_lck()` assumes `cmnd->device->hostdata` points to valid ITNIM data and uses `host_scribble` as the in-flight HAL handle. ITNIM state transitions cross interrupt context and workqueue context; list membership and `fc_rport` lifetime depend on careful sequencing. LUN masking changes both hardware policy and SCSI device scan flags.

Study notes: follow three paths separately: command I/O flow, task-management/error recovery flow, and ITNIM/rport discovery flow. `bfad_im_supported_speeds()` and `bfad_fc_host_init()` are the host-capability population helpers that pair with `bfad_attr.c`.

## `sources/bpf-next/drivers/scsi/bfa/bfad_im.h`
Purpose: declares initiator-mode interfaces, small helper types, and per-command/per-port/per-ITNIM structures shared across IM-related source files.

Important symbols/configuration: `struct bfad_cmd_priv` stores task-management wait/completion state in `scsi_cmd_priv`. `struct bfad_itnim_data_s` is the per-rport `dd_data` payload used to find the driver ITNIM. `struct bfad_im_port_s` owns the SCSI host, mapped-ITNIM list, bindings, and optional `fc_vport`. `struct bfad_itnim_s` holds FC transport/workqueue/rport linkage and queue-depth timestamps. Exported constants include target/LUN limits and TM timeouts.

Dependencies: includes `bfa_fcs.h` and relies on driver types from `bfad_drv.h` in function prototypes. Consumers include `bfad_im.c`, `bfad_attr.c`, and `bfad_bsg.c`.

Integration role: this is the IM-facing contract between the transport/data-path code and the rest of the driver. It also provides the `bfad_get_im_port()` inline accessor and vendor-event posting helper `bfad_im_post_vendor_event()`.

Risks: `bfad_itnim_s` state is manipulated from different contexts; only the enum and fields are declared here, so readers must infer locking from callers. `bfad_cmd_priv.status` packs two meanings into one word: IO completion bit and shifted `bfi_tskim_status`, which is compact but easy to misuse. `bfad_im_post_vendor_event()` queues work only if `BFAD_FC4_PROBE_DONE` is set, so event delivery depends on broader probe state.

Study notes: use this header as the map for object relationships. `fc_rport->dd_data -> bfad_itnim_data_s -> bfad_itnim_s` is a recurring lookup chain across attribute, BSG, and queuecommand paths.

## `sources/bpf-next/drivers/scsi/bfa/bfi.h`
Purpose: defines the low-level firmware interface (BFI) message formats, DMA segment conventions, queue structures, and hardware-facing enums shared by the driver and adapter firmware.

Important symbols/configuration: core transport types include `struct bfi_mhdr_s`, `union bfi_addr_u`, `struct bfi_sge_s`, `struct bfi_sgpg_s`, and queue helpers/macros like `BFI_MSGQ_FREE_CNT`. Message-class enums (`enum bfi_mclass`) partition firmware services. This file also declares many H2I/I2H message layouts for IOC, port, ABLK, CEE, SFP, flash, diagnostics, PHY, FRU, and related services. Packing is explicit via `#pragma pack(1)` in large regions.

Dependencies: imports shared definitions from `bfa_defs.h` and `bfa_defs_svc.h`. Higher-level modules such as `bfad_bsg.c` and lower HAL code use these structs as the wire/image ABI.

Integration role: this header underpins the whole driver/firmware ABI. Many higher-level APIs in the `bfa_*` layer are ultimately marshalling into these message formats and DMA descriptors.

Risks: this is ABI-critical layout code. Endianness-sensitive bitfields (`struct bfi_sge_s`, various packed fields) and packed structs mean compiler/layout assumptions matter. Macros calculating DMA segment counts and tag/offset mappings are fundamental to buffer management. Changing sizes/order here would break firmware communication.

Study notes: read this as a protocol definition, not algorithmic code. The most immediately relevant pieces to the visible subset are IOC/port/flash/diag/PHY/FRU messages and the generic SG/DMA helpers that support BSG passthrough and statistics operations.

## `sources/bpf-next/drivers/scsi/bfa/bfi_ms.h`
Purpose: extends the base BFI protocol with message definitions for IOCFC, FC port, FCXP, UF receive, login services, rport, ITNIM, IOIM, and TSKIM paths used by Fibre Channel operation.

Important symbols/configuration: `struct bfi_iocfc_cfg_s` and `struct bfi_iocfc_cfgrsp_s` define queue/config DMA layout exchanged during IOCFC initialization. FC port, FCXP, rport, ITNIM, IOIM, and task-management messages each have dedicated enums and packed request/response structs. Notable runtime enums include `enum bfi_ioim_status` and `enum bfi_tskim_status`, which are consumed directly in `bfad_im.c`.

Dependencies: builds on `bfi.h` plus FC-specific public headers `bfa_fc.h` and `bfa_defs_svc.h`. It supplies wire-format details for the lower BFA FC services that the visible driver shim calls.

Integration role: this header bridges the generic firmware interface to the actual FC initiator/control message sets used for login, remote-port management, I/O submission/completion, and task management. In this subset, it explains status codes and message structures referenced indirectly by callbacks and helpers.

Risks: same ABI/layout sensitivity as `bfi.h`, with additional protocol semantics. Completion status enums are contractually important; the comments around `enum bfi_ioim_status` encode host-driver behavior assumptions. Multiple structs include packed bitfields and network-order fields, so decoding/encoding mistakes can be subtle.

Study notes: for this subset, focus on `bfi_ioim_status`, `bfi_tskim_status`, FCXP send request/response, IOCFC config response (`pbc_cfg`, boot WWNs, queue regs), and rport/itnim message definitions. These give the semantic background for the driver callbacks and control paths in `bfad_im.c` and `bfad_bsg.c`.
