## `sources/bpf-next/drivers/scsi/qla1280.h`
Purpose: hardware/firmware ABI header for the legacy QLogic ISP1280/12160 parallel SCSI driver. It defines register access helpers, mailbox commands/statuses, NVRAM layout, queue entry wire formats, and the driver’s core host state container.

Important symbols/configuration: `RD_REG_WORD`/`WRT_REG_WORD` abstract MMIO vs port I/O; `struct device_reg` maps chip registers and mailbox area; `struct nvram` is the persisted adapter configuration image; `struct cmd_entry`, `cont_entry`, `response`, `mrk_entry`, and the A64 variants define request/response ring formats; `struct scsi_qla_host` ties Linux SCSI host state to rings, mailboxes, NVRAM, and firmware metadata.

Dependencies/integration: relies on kernel SCSI, PCI, DMA, completion, timer, and endian types; this header is the contract between driver code and ISP firmware/hardware, so field ordering and sizes are ABI-critical.

Risks/study notes: heavy use of packed-by-convention structs with bitfields and fixed-width fields makes layout assumptions sensitive; many magic mailbox/status codes are shared protocol surface; `MAX_OUTSTANDING_COMMANDS`, queue entry counts, and A64 entry types are key when tracing queue management or DMA bugs.

## `sources/bpf-next/drivers/scsi/qla2xxx/Kconfig`
Purpose: build-time configuration for the Fibre Channel `qla2xxx` stack and optional target-mode fabric module.

Important symbols/configuration: `SCSI_QLA_FC` enables the main PCI/PCIe FC HBA driver and selects `FW_LOADER` and `BTREE`; `TCM_QLA2XXX` enables target-core integration for 24xx+ HBAs; `TCM_QLA2XXX_DEBUG` adds debug/jammer support when target mode is enabled.

Dependencies/integration: depends on `PCI`, `HAS_IOPORT`, `SCSI`, `SCSI_FC_ATTRS`; target mode additionally depends on `TARGET_CORE` and `LIBFC`. Help text documents firmware filenames expected from `linux-firmware`.

Risks/study notes: firmware loading is an external runtime dependency; `depends on NVME_FC || !NVME_FC` is effectively always true and mainly avoids Kconfig select/dependency friction rather than gating behavior.

## `sources/bpf-next/drivers/scsi/qla2xxx/Makefile`
Purpose: aggregates the `qla2xxx` driver objects and wires them to Kconfig selections.

Important symbols/configuration: `qla2xxx-y` lists the composite objects, including init/mbx/IOCB/ISR, debug/sysfs, target mode glue, template dumping, NVMe, and EDIF support; `obj-$(CONFIG_SCSI_QLA_FC)` builds `qla2xxx.o`; `obj-$(CONFIG_TCM_QLA2XXX)` builds `tcm_qla2xxx.o`.

Dependencies/integration: this is the module composition point showing that `qla_attr.o` and `qla_bsg.o` are part of the main FC driver, while `tcm_qla2xxx.o` is separate.

Risks/study notes: object list is the quickest map of major subsystems; changes here affect link-time feature inclusion and can silently alter runtime capability exposure.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_attr.c`
Purpose: sysfs and FC transport attribute implementation for qla2xxx, plus NPIV vport lifecycle hooks exposed through the FC transport class.

Important symbols/configuration: binary sysfs files include `fw_dump`, `nvram`, `optrom`, `optrom_ctl`, `vpd`, `sfp`, `reset`, `issue_logo`, `xgmac_stats`, and `dcbx_tlv`; host attributes expose firmware/hardware identity, link/topology, beacon/ZIO controls, flash version fields, statistics, speeds, MPI state, and dual-initiator mode knobs (`qlini_mode`, `ql2xexchoffld`, `ql2xiniexchg`); `qla2xxx_transport_functions` and `_vport_functions` register FC transport callbacks; `qla24xx_vport_create/delete/disable` manage NPIV hosts and optional QoS queue pairs.

Dependencies/integration: depends on `qla_def.h`, `qla_target.h`, sysfs binary attributes, SCSI host class, FC transport helpers, DMA/vmalloc, and many hardware-generation capability macros (`IS_FWI2_CAPABLE`, `IS_CNA_CAPABLE`, `IS_QLA27XX`, etc.). This file is the main user-kernel control/inspection surface for the driver.

Risks/study notes: many write paths mutate persistent flash/NVRAM or trigger resets, so locking (`optrom_mutex`), online checks, and capability checks are critical; return conventions vary (`0`, `-EINVAL`, `-EAGAIN`) across similar failure cases; several operations stage data in temporary buffers before committing, so state machine fields like `optrom_state` matter when auditing races or partial updates.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_bsg.c`
Purpose: BSG request handling for qla2xxx, covering ELS/CT passthrough, vendor diagnostics, flash operations, management commands, and timeout/abort cleanup.

Important symbols/configuration: `qla24xx_bsg_request` dispatches by FC BSG message code; `qla2x00_process_els` and `qla2x00_process_ct` build passthrough SRBs; `qla2x00_process_vendor_specific` fans out many vendor opcodes such as loopback, A84 reset/update/mgmt, IIDMA, flash read/write, FRU/I2C, bidirectional IOCBs, serdes ops, BBCR, D-port diagnostics, private stats, host stats/port management, mailbox passthrough, and image validation; `qla2x00_bsg_job_done` and `qla2x00_bsg_sp_free` are the SRB completion/free path; `qla24xx_bsg_timeout` searches outstanding queues and aborts timed-out BSG SRBs.

Dependencies/integration: depends on `qla_def.h`, `qla_gbl.h`, `qla_bsg.h` ABI constants, BSG core, DMA mapping/coherent memory, workqueues, completions, and generation-specific helper routines. It bridges userspace management tools to mailbox/IOCB firmware interfaces.

Risks/study notes: this is a high-risk boundary because it mixes user-controlled payloads, DMA mapping, firmware commands, and many hardware-specific branches; completion semantics are inconsistent by design in places, with some helpers always returning `0` and encoding status in `vendor_rsp`, while others return errno directly; timeout recovery walks outstanding SRBs under qpair locks and may force `bsg_job_done` if firmware abort does not finish, making lifetime/refcount correctness central.

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_bsg.h`
Purpose: shared UAPI-like internal ABI header for qla2xxx BSG vendor commands, status codes, and request/response payload layouts.

Important symbols/configuration: vendor opcodes `QL_VND_*` define the command namespace used by `qla_bsg.c`; `EXT_STATUS_*` defines vendor reply status values distinct from SCSI `DID_*`; packed structs such as `qla_bsg_a84_mgmt`, `qla_port_param`, `qla_mbx_passthru`, `qla_image_version_list`, `qla_i2c_access`, `qla_flash_update_caps`, `qla_bbcr_data`, `qla_dport_diag(_v2)`, `qla_active_regions`, and `qla_drv_attr` describe payload formats.

Dependencies/integration: included by BSG implementation and extended by `qla_edif_bsg.h`; these definitions are the command ABI expected by user-space tools issuing FC_BSG vendor requests.

Risks/study notes: all structs are packed and size-sensitive, so any field change is protocol-breaking; command/status numbering must stay synchronized with dispatch logic in `qla_bsg.c`; this header is the best starting point for decoding opaque vendor BSG traffic before tracing implementation details.
