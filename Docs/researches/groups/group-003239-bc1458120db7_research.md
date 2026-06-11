## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_transport.c`
Purpose: SAS transport-layer glue for the `mpi3mr` driver. It translates MPI3 config/admin interactions into Linux SAS objects (`sas_phy`, `sas_port`, `sas_rphy`), exposes expanders/end devices, handles reset-time topology refresh, and provides SAS transport callbacks.

Important symbols/configuration: `mpi3mr_post_transport_req()` serializes transport/admin commands through `mrioc->transport_cmds`, waits on a completion, and faults the IOC on timeout. Discovery/topology management centers on `mpi3mr_sas_host_add()`, `mpi3mr_sas_host_refresh()`, `mpi3mr_sas_port_add()/remove()`, `mpi3mr_expander_add()/remove()/node_remove()`, and `mpi3mr_update_links()`. SMP helpers include `mpi3mr_report_manufacture()`, `mpi3mr_get_expander_phy_error_log()`, `mpi3mr_expander_phy_control()`, and `mpi3mr_transport_smp_handler()`. Exported transport ops are wired through `mpi3mr_transport_functions`.

Dependencies: Linux SAS transport APIs (`sas_phy_alloc/add`, `sas_port_alloc_num/add/delete`, `sas_end_device_alloc`, `sas_expander_alloc`, `sas_rphy_add`), BSG, DMA coherent/mapping APIs, list/spinlock/mutex/completion primitives, and many driver-private config helpers such as `mpi3mr_cfg_get_*`, `mpi3mr_admin_request_post()`, `mpi3mr_add_sg_single()`, and target/enclosure lookup/refcount helpers.

Integration role: this file is the runtime bridge between firmware-discovered SAS topology and upper Linux SCSI/SAS transport state. It is invoked on target reporting/removal, device events, and controller reset recovery, and it also implements user-facing SMP passthrough and phy maintenance operations.

Risks: topology mutation is highly stateful and lock-sensitive (`sas_node_lock`, `tgtdev_lock`, `transport_cmds.mutex`), so ordering bugs or refcount mistakes would be hard to debug. Several failure paths only log and continue; visible examples include `sas_rphy_add()` failure in `mpi3mr_sas_port_add()` not aborting object setup, and unchecked allocation results for `sas_port_alloc_num()`/`sas_end_device_alloc()`/`sas_expander_alloc()`. The single shared `transport_cmds` slot is a serialization bottleneck and returns generic failures when busy. SMP/BSG paths subtract 4 bytes from mapped payload lengths without local validation in this file.

Study notes: the file’s core model is `sas_node` -> `sas_port` -> `sas_phy`, keyed by SAS address plus `hba_port`. Reset handling is incremental rather than rebuild-from-scratch: `mpi3mr_refresh_sas_ports()` reconciles phy masks/port IDs, while `mpi3mr_refresh_expanders()` marks existing expanders non-responding, re-discovers live ones, then removes stale nodes. `mpi3mr_get_sas_negotiated_logical_linkrate()` shows the preferred data source order: cached `DevicePage0`, then expander phy page, then HBA phy page.

## `sources/bpf-next/drivers/scsi/mpt3sas/Kconfig`
Purpose: Kconfig entry points for building the `mpt3sas` SCSI/SAS host driver and tuning its scatter-gather limits.

Important symbols/configuration: `SCSI_MPT3SAS` is the main tristate, gated by `PCI && SCSI`, and it selects `SCSI_SAS_ATTRS`, `RAID_ATTRS`, and `IRQ_POLL`. `SCSI_MPT2SAS_MAX_SGE` and `SCSI_MPT3SAS_MAX_SGE` are integer tuning knobs with range `16..256` and default `128`. `SCSI_MPT2SAS` is a legacy compatibility symbol that simply selects `SCSI_MPT3SAS`.

Dependencies: kernel Kconfig infrastructure plus the SAS/RAID attribute and IRQ polling subsystems selected here.

Integration role: this file determines whether the driver is compiled as built-in/module and exposes per-generation SG-entry limits that likely shape queue/request sizing elsewhere in the driver.

Risks: SG limit tuning trades memory footprint against I/O scatter-gather capacity; lowering it can reduce per-controller memory but may constrain large I/O segmentation. The legacy `SCSI_MPT2SAS` alias preserves old configs but can hide the fact that the actual built driver is `mpt3sas`.

Study notes: both “MPT2SAS” and “MPT3SAS” max-SGE options live under the same driver symbol, so this tree keeps compatibility/per-generation tuning in Kconfig rather than splitting build targets.

## `sources/bpf-next/drivers/scsi/mpt3sas/Makefile`
Purpose: build recipe for the `mpt3sas` driver.

Important symbols/configuration: `obj-$(CONFIG_SCSI_MPT3SAS) += mpt3sas.o` creates the aggregate module/object when the Kconfig symbol is enabled. `mpt3sas-y` lists the linked translation units: `mpt3sas_base.o`, `mpt3sas_config.o`, `mpt3sas_scsih.o`, `mpt3sas_transport.o`, `mpt3sas_ctl.o`, `mpt3sas_trigger_diag.o`, `mpt3sas_warpdrive.o`, and `mpt3sas_debugfs.o`.

Dependencies: directly tied to `CONFIG_SCSI_MPT3SAS`; otherwise standard kbuild composite-object behavior.

Integration role: this is the composition point showing that transport, config, control, diagnostics, and debugfs are all part of one driver object rather than separate modules.

Risks: no visible per-feature conditionals here, so enabling `SCSI_MPT3SAS` pulls in the full listed object set. Object order can matter for symbol resolution only indirectly, but the main implication is tight coupling inside one module.

Study notes: this file is useful as a quick subsystem map of the driver’s source layout.

## `sources/bpf-next/drivers/scsi/mpt3sas/mpi/mpi2.h`
Purpose: protocol/ABI header for Broadcom/LSI MPI v2.x controllers. It defines on-wire/on-register layouts, message functions, IOC statuses, queue descriptors, and scatter-gather element formats used by the driver/firmware interface.

Important symbols/configuration: version macros (`MPI2_VERSION_*`, `MPI25_VERSION`, `MPI26_VERSION`, `MPI2_HEADER_VERSION`); IOC state and fault ranges; `MPI2_SYSTEM_INTERFACE_REGS` plus MMIO offsets; request/reply descriptor structs and unions; message function codes such as `MPI2_FUNCTION_SMP_PASSTHROUGH`, `MPI2_FUNCTION_IO_UNIT_CONTROL`, `MPI2_FUNCTION_MCTP_PASSTHROUGH`; IOC status codes; common request/reply headers; MPI and IEEE SGE structs/unions plus flag/length manipulation macros.

Dependencies: relies on kernel-style integer typedefs (`U8/U16/U32/U64`) supplied elsewhere. Driver code consuming this header must also handle endian conversion correctly because these definitions are ABI shapes, not host-native business objects.

Integration role: this header is foundational binary-tooling material. It defines the exact structure layouts and bitfields that higher driver code uses for MMIO register access, request queue posting, reply decoding, and DMA SGL construction.

Risks: ABI correctness is critical; any field-size, bit-shift, or constant mismatch would corrupt controller communication. The header mixes MPI 2.0, 2.5, and 2.6 variants, so using the wrong family-specific constant or descriptor type on a given product is a real compatibility hazard. Several macros are explicitly read-modify-write (`MPI2_pSGE_SET_*`), which is easy to misuse if fields are not zero-initialized first.

Study notes: the most valuable anchors are `MPI2_SYSTEM_INTERFACE_REGS` for register programming, the request/reply descriptor unions for queue formats, and the SGE flag macros for DMA list construction. The long version history is also a compatibility map showing which features/constants were added in later protocol revisions.
