## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_transport.c`
- Purpose: bridges `mpt3sas` firmware/config pages and the Linux SAS transport class. It builds/removes SAS ports and phys, exposes link/error/slot/enclosure operations, and sends SMP passthrough requests for expanders.
- Important symbols: `_transport_set_identify()` populates `struct sas_identify` from SAS device page 0; `mpt3sas_transport_port_add()/..._remove()` own port lifecycle; `mpt3sas_transport_add_host_phy()/...add_expander_phy()` publish phys; `_transport_get_linkerrors()`, `_transport_phy_reset()`, `_transport_phy_enable()`, `_transport_phy_speed()` back the transport callbacks; `_transport_smp_handler()` handles BSG SMP jobs.
- Dependencies: Linux SAS transport APIs (`sas_phy_alloc`, `sas_port_add`, `sas_rphy_add`, `sas_end_device_alloc`, `sas_expander_alloc`), MPT config accessors and internal discovery objects from `mpt3sas_base.h`, DMA-coherent buffers for SMP payloads, and adapter-global `transport_cmds` serialization.
- Integration role: exports `mpt3sas_transport_functions` for transport attachment and `mpt3sas_transport_done()` as the internal completion path for transport-generated firmware commands.
- Risks: transport command paths are single-threaded through `ioc->transport_cmds`; timeouts can escalate to host reset. `_transport_expander_phy_control()` sets `RequestDataLength` using `sizeof(struct phy_error_log_request)` instead of `phy_control_request`, which looks like a request-size bug. The expander report-manufacture gate compares `sas_identify.device_type` against MPI device-info constants rather than SAS transport enums, which may suppress the call unless values happen to match.
- Study notes: most state is split across `_sas_node`, `_sas_port`, `_sas_phy`, `_sas_device`, and `hba_port`; the port add/remove code is the best entry point for understanding how firmware discovery becomes Linux transport objects.

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.c`
- Purpose: implements runtime diagnostic-trigger handling for `mpt3sas`, releasing trace buffers and emitting a synthetic diagnostic-trigger event when configured trigger conditions match.
- Important symbols: `mpt3sas_trigger_master()`, `..._event()`, `..._scsi()`, and `..._mpi()` evaluate configured trigger tables; `mpt3sas_process_trigger_data()` records release metadata and invokes `_mpt3sas_raise_sigio()`; `_mpt3sas_raise_sigio()` packages a fake `MPI3_EVENT_DIAGNOSTIC_TRIGGER_FIRED` event into the driver event log.
- Dependencies: trigger configuration/state stored on `struct MPT3SAS_ADAPTER` (`diag_trigger_*`, `diag_buffer_status`, `htb_rel`, `diag_trigger_lock`), plus helper hooks like `mpt3sas_send_diag_release()`, `mpt3sas_send_trigger_data_event()`, and `mpt3sas_ctl_add_to_event_log()`.
- Integration role: sits between low-level error/event paths and the diag-buffer/event-log subsystem; it converts internal faults or matched SCSI/MPI/event conditions into a user-visible diagnostic release reason.
- Risks: `mpt3sas_process_trigger_data()` computes `trig_data` from `event_data` before the later null-check, so a null caller would fault. In `mpt3sas_trigger_event()`, the `MPI2_EVENT_LOG_ENTRY_ADDED` qualifier-match path sets `found_match` but skips `diag_trigger_active`, allowing duplicate trigger emission races.
- Study notes: the control flow is intentionally conservative: no trigger fires unless the trace buffer is registered, unreleased, and no other trigger is active.

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_diag.h`
- Purpose: defines the binary trigger configuration and trigger-event payload formats shared inside the driver and exposed through driver interfaces such as sysfs/binary blobs.
- Important symbols: trigger-type IDs (`MPT3SAS_TRIGGER_*`), file-name constants (`diag_trigger_*`), master-trigger bitmask flags, and the configuration structs `SL_WH_*_TRIGGERS_T` plus `SL_WH_TRIGGERS_EVENT_DATA_T`.
- Dependencies: includes only basic kernel types plus mixed legacy integer aliases like `U8`; the actual producer/consumer logic lives in `mpt3sas_trigger_diag.c`.
- Integration role: this is effectively the trigger ABI header for the driver’s diagnostic configuration and fired-event payloads.
- Risks: layout is ABI-relevant but not marked `__packed`; correctness relies on the natural layout matching what the rest of the driver and tooling expect. The header mixes `uint*_t` and `U8`, so callers need the exact same type environment.
- Study notes: `NUM_VALID_ENTRIES` is 20 across event/SCSI/MPI trigger tables, matching the persistent-page limits in `mpt3sas_trigger_pages.h`.

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_trigger_pages.h`
- Purpose: describes persistent driver trigger configuration pages stored via MPI extended config pages for newer controllers.
- Important symbols: extended page type `MPI2_CONFIG_EXTPAGETYPE_DRIVER_PERSISTENT_TRIGGER`; page versions 0-4; page 0 `TriggerFlags`; pages 1-4 carrying master, MPI-event, SCSI-sense, and IOCStatus/loginfo trigger arrays.
- Dependencies: relies on `mpi/mpi2_cnfg.h` for `MPI2_CONFIG_EXTENDED_PAGE_HEADER` and MPI integer types.
- Integration role: provides the on-controller persistent-storage schema parallel to the in-memory trigger structs from `mpt3sas_trigger_diag.h`.
- Risks: these structs are firmware-facing layout contracts; any field-size or packing drift would break persistence compatibility. Max-entry constants are fixed at 20 for the array pages.
- Study notes: page 0 is the validity bitmap; pages 1-4 carry the actual payloads. That separation is useful when tracing how trigger config is serialized.

## `sources/bpf-next/drivers/scsi/mpt3sas/mpt3sas_warpdrive.c`
- Purpose: enables and programs “WarpDrive” direct I/O, bypassing RAID-volume I/O translation for eligible RAID0 requests by rewriting them to member-disk LBAs/handles.
- Important symbols: `_warpdrive_disable_ddio()` clears `direct_io_enabled` across all volumes; `mpt3sas_get_num_volumes()` counts RAID volumes; `mpt3sas_init_warpdrive_properties()` validates whether a volume is eligible and fills per-volume geometry; `mpt3sas_setup_direct_io()` rewrites READ/WRITE(10/16) requests to physical-disk targets.
- Dependencies: RAID config-page helpers from `mpt3sas_base.h`, `_raid_device` metadata, `scsi_cmnd`, and unaligned CDB helpers from `<linux/unaligned.h>`.
- Integration role: this is an optimization layer for a very narrow hardware/firmware mode: single exposed RAID0 WarpDrive volumes with compatible member geometry.
- Risks: stripe/block size validation only checks the first set bit via `find_first_bit()`, so non-power-of-two values would still yield an exponent rather than being rejected explicitly. Direct I/O is limited to single-stripe READ/WRITE(10/16) requests and silently falls back otherwise.
- Study notes: the eligibility checks are strict by design: more than one volume, exposed member disks, unsupported member LBA width, non-RAID0, or oversized member count all disable the feature.

## `sources/bpf-next/drivers/scsi/mvme147.c`
- Purpose: legacy built-in SCSI host driver for Motorola MVME147 boards using the WD33C93 core plus board-specific DMA and IRQ wiring.
- Important symbols: `mvme147_intr()` dispatches either WD33C93 core interrupts or DMA acknowledgements; `dma_setup()` programs the PCC DMA engine from the current `scsi_pointer`; `mvme147_host_template` binds the generic WD33C93 methods; `mvme147_init()/mvme147_exit()` manage board detection and host registration.
- Dependencies: `wd33c93.h`, board registers from `<asm/mvme147hw.h>`, legacy cache-management helpers, and fixed physical addresses/IRQs.
- Integration role: thin board glue around the generic WD33C93 SCSI core.
- Risks: the DMA path uses old `virt_to_bus()` and manual cache maintenance, so it is tightly coupled to this platform’s memory model. `mvme147_exit()` even notes “Make sure DMA is stopped!” but does not enforce more than freeing IRQs and host state.
- Study notes: nearly everything interesting is board glue; the SCSI protocol engine lives in the shared WD33C93 code.

## `sources/bpf-next/drivers/scsi/mvme147.h`
- Purpose: small header carrying MVME147-specific queue-depth defaults and legacy function prototypes.
- Important symbols: `CMD_PER_LUN`, `CAN_QUEUE`, and the old-style `mvme147_detect()` / `mvme147_release()` declarations.
- Dependencies: basic Linux types and SCSI host declarations from includers.
- Integration role: configuration shim for the MVME147 front-end.
- Risks: the declared detect/release prototypes do not match the visible module’s actual init/exit style, so this header is partly historical baggage.
- Study notes: the practical value here is the queue-depth constants; most logic is in `mvme147.c`.

## `sources/bpf-next/drivers/scsi/mvme16x_scsi.c`
- Purpose: platform driver that instantiates an NCR53C710 SCSI host on MVME16x boards using the shared `53c700` core.
- Important symbols: `mvme16x_probe()` validates machine type and board config, fills `NCR_700_Host_Parameters`, calls `NCR_700_detect()`, requests the IRQ, enables PCCchip2 interrupt routing, and scans the bus; `mvme16x_device_remove()` undoes that state.
- Dependencies: platform bus, MVME16x board registers/constants, `53c700.h`, and SPI transport headers pulled in for the generic SCSI stack.
- Integration role: board-specific probe/remove wrapper around the generic NCR53C710 driver.
- Risks: probe returns `-ENODEV` through the common `out:` path even for allocation or setup failures, which loses failure specificity. Interrupt enablement is hard-coded through a raw big-endian register at `0xfff4202c`.
- Study notes: unlike the older MVME147 driver, this one is structured as a platform driver and delegates almost all controller behavior to the NCR_700 core.

## `sources/bpf-next/drivers/scsi/mvsas/Kconfig`
- Purpose: Kconfig entry points for the Marvell `mvsas` SAS/SATA driver family.
- Important symbols: `SCSI_MVSAS` main tristate depends on `PCI && HAS_IOPORT` and selects `SCSI_SAS_LIBSAS` and `FW_LOADER`; `SCSI_MVSAS_DEBUG` adds `MV_DEBUG`; `SCSI_MVSAS_TASKLET` switches interrupt handling to tasklet mode.
- Dependencies: kernel Kconfig infrastructure and the libsas/fw_loader subsystems.
- Integration role: build-time feature selection for the Marvell 88SE64xx/88SE94xx driver.
- Risks: `SCSI_MVSAS_DEBUG` defaults to `y`, so debug logging is opt-out rather than opt-in.
- Study notes: `SCSI_MVSAS_TASKLET` changes the interrupt execution model materially, so it is relevant when reading `mv_init.c`.

## `sources/bpf-next/drivers/scsi/mvsas/Makefile`
- Purpose: build recipe for the `mvsas` driver.
- Important symbols: `ccflags-$(CONFIG_SCSI_MVSAS_DEBUG) := -DMV_DEBUG`; the module is linked from `mv_init.o`, `mv_sas.o`, `mv_64xx.o`, and `mv_94xx.o`.
- Dependencies: `CONFIG_SCSI_MVSAS` and `CONFIG_SCSI_MVSAS_DEBUG`.
- Integration role: ties common init/core code to the two chip-family back ends.
- Risks: none in logic; the main implication is that debug behavior is compile-time, not dynamic.
- Study notes: the split maps cleanly to one common layer plus separate 64xx and 94xx hardware dispatch implementations.

## `sources/bpf-next/drivers/scsi/mvsas/mv_64xx.c`
- Purpose: hardware-dispatch implementation for Marvell 64xx-family SAS/SATA HBAs.
- Important symbols: `mvs_64xx_init()` performs reset, ring/DMA programming, PHY setup, endian mode, interrupt coalescing, and IRQ mask setup; `mvs_64xx_phy_reset()/...enable()/...disable()/...set_link_rate()` control PHYs; `mvs_64xx_assign_reg_set()/...free_reg_set()` manage SATA register sets; `mvs_64xx_make_prd()` emits 64-entry PRD tables; `mvs_64xx_dispatch` exports the family vtable.
- Dependencies: shared helpers/macros from `mv_sas.h`, `mv_64xx.h`, and `mv_chips.h`; PCI config space for non-SoC parts; MMIO register programming throughout.
- Integration role: one branch of the `mvs_dispatch` abstraction used by `mv_init.c` and the common core.
- Risks: several routines busy-wait with no explicit timeout (`mvs_64xx_command_active()`), and SoC `isr_status()` returns a synthetic `1`, so the real filtering is deferred to later logic. The code also relies on many undocumented magic values for PHY tuning and reset behavior.
- Study notes: the init path is the best map of hardware expectations: reset controller, set addresses/rings, enable transmitters, hard-reset phys, clear IRQ state, then start queues and unmask interrupts.

## `sources/bpf-next/drivers/scsi/mvsas/mv_64xx.h`
- Purpose: register map and small data-structure header for the 64xx family.
- Important symbols: BAR register enums (`MVS_GBL_CTL`, `MVS_PCS`, `MVS_INT_*`), PCI config registers, vendor-specific PHY register addresses, `MAX_LINK_RATE` fixed at `SAS_LINK_RATE_3_0_GBPS`, and `struct mvs_prd`.
- Dependencies: Linux types and SAS link-rate enums from includers.
- Integration role: supplies the constants used by `mv_64xx.c` and shared chip helpers.
- Risks: `struct mvs_prd` is a wire/DMA layout contract, so its exact field order matters. The register enums expose the 64xx split-port MMIO layout that shared helpers depend on.
- Study notes: compare this header with `mv_94xx.h` to see how the dispatch layer hides family-specific register topology.

## `sources/bpf-next/drivers/scsi/mvsas/mv_94xx.c`
- Purpose: hardware-dispatch implementation for Marvell 94xx-family SAS/SATA HBAs, including revision-specific PHY tuning and SGPIO support.
- Important symbols: `mvs_94xx_init()` programs global/port state, per-PHY tuning, queues, interrupts, timers, and SGPIO; `set_phy_tuning()`, `set_phy_ffe_tuning()`, and `set_phy_rate()` apply revision-sensitive analog settings; `mvs_94xx_non_spec_ncq_error()` recovers tasks from non-specific NCQ errors; `mvs_94xx_gpio_write()` exposes SGPIO LED control; `mvs_94xx_dispatch` exports the family vtable.
- Dependencies: shared Marvell core plus `mv_94xx.h` register definitions, PCI revision IDs, and per-HBA tuning blobs in `mvi->hba_info_param`.
- Integration role: the newer-chip counterpart to `mv_64xx.c`, adding SGPIO and more involved PHY analog tuning under the same dispatch API.
- Risks: tuning paths are full of revision-dependent magic constants and hard-coded defaults, so regressions are easy when adding new silicon revisions. `mvs_94xx_fix_dma()` uses chained PRD handling only for A0/B0 and otherwise does nothing, reflecting fragile hardware workarounds rather than a uniform model.
- Study notes: the PHY setup sequence is stricter than 64xx: disable PHY, set SAS address, load tuning from HBA data/defaults, re-enable, then hard-reset and detect port type.

## `sources/bpf-next/drivers/scsi/mvsas/mv_94xx.h`
- Purpose: register map, revision IDs, SGPIO definitions, and data layouts for the 94xx family.
- Important symbols: `VANIR_*_REV`, expanded host/global register enums, SGPIO register/bit definitions, `union reg_phy_cfg`, `struct mvs_prd_imt`, packed `struct mvs_prd`, and helper macros like `w_reg_set_enable`.
- Dependencies: Linux types and SAS link-rate enums from includers.
- Integration role: configuration contract for `mv_94xx.c` and the shared helpers operating on 94xx MMIO space.
- Risks: `union reg_phy_cfg` and `struct mvs_prd_imt` use C bitfields, which are compiler-layout-sensitive but acceptable here because they stay inside the driver. `MAX_LINK_RATE` is 6Gbps, so common helpers using `mvs_hw_max_link_rate()` become family-dependent through macro expansion.
- Study notes: this header carries much of the 94xx complexity, especially SGPIO and PHY analog register descriptions.

## `sources/bpf-next/drivers/scsi/mvsas/mv_chips.h`
- Purpose: shared low-level MMIO/PIO helpers and chip-family-independent inline routines for the Marvell SAS drivers.
- Important symbols: register access macros (`mr32`, `mw32`, `mw32_f`), command-port helpers `mvs_cr32()/mvs_cw32()`, split-port accessors for PHY/CFG/VSR/IRQ registers, common PHY tuning `mvs_phy_hacks()`, interrupt worker `mvs_int_full()`, and generic ring/PRD helpers.
- Dependencies: assumes the includer provides `struct mvs_info`, register enums, and dispatch macros like `MVS_CHIP_DISP`.
- Integration role: this is the shared substrate used by both `mv_64xx.c` and `mv_94xx.c`.
- Risks: the `iow16`/`iow8` macros are visibly malformed compared with `iow32` and appear to pass the wrong arguments to `outw/outb`; they are likely unused, but the definitions are suspicious. `mvs_write_port_cfg_addr()` and `mvs_write_port_vsr_addr()` add fixed `mdelay(10)` delays on every address write, which is simple but expensive.
- Study notes: `mvs_int_full()` is the core interrupt demux path: RX completion, per-port events, family-specific NCQ error handling, SATA-reg-set cleanup, then central interrupt ack.

## `sources/bpf-next/drivers/scsi/mvsas/mv_defs.h`
- Purpose: central constant catalog for the Marvell SAS driver: chip IDs, queue sizes, register bits, protocol encodings, and command/status layout flags.
- Important symbols: chip flavors, queue/ring sizes, max phys/devices, global and per-port register-bit definitions, TX/RX ring field encodings, PHY event bits, STP/SSP/SMP command-table constants, and PCI config bit masks.
- Dependencies: none beyond general kernel integer definitions and includer-provided SAS constants.
- Integration role: shared semantic layer for all `mvsas` source files.
- Risks: some bit positions are reused across families, e.g. `CINT_I2C_SLAVE` and `CINT_NON_SPEC_NCQ_ERROR` both map to bit 25, so callers must know which hardware family they are talking to. This header is effectively part of the hardware ABI for MMIO programming.
- Study notes: reading this header first makes the init and interrupt code in `mv_64xx.c` and `mv_94xx.c` much easier to follow.

## `sources/bpf-next/drivers/scsi/mvsas/mv_init.c`
- Purpose: common PCI/lifecycle layer for the `mvsas` driver, wiring libsas transport callbacks to chip-family dispatch implementations and managing host allocation, DMA memory, IRQs, and sysfs attributes.
- Important symbols: `mvs_chips[]` selects family capabilities and dispatch tables; `mvs_transport_ops` binds libsas callbacks; `mvs_alloc()/mvs_free()` manage DMA rings, slots, bulk buffers, and pools; `mvs_pci_init()/mvs_pci_remove()` implement PCI probe/remove; `interrupt_coalescing` is a module-global tunable exposed via sysfs.
- Dependencies: PCI, libsas (`sas_domain_attach_transport`, `sas_register_ha`), shared `mv_sas.h` types, and family dispatch tables from `mv_64xx.c` / `mv_94xx.c`.
- Integration role: this is the top-level driver entry point and the glue between generic libsas behavior and Marvell-family MMIO back ends.
- Risks: the probe error paths do not fully unwind partially created `mvi`/`shost` state before `pci_release_regions()`/`pci_disable_device()`, so failure after some allocations may leak memory. `interrupt_coalescing_store()` uses `sscanf()` on the sysfs buffer and returns `strlen(buffer)` instead of the provided `size`, which is not ideal for sysfs semantics.
- Study notes: the architecture is layered cleanly: PCI probe picks a `mvs_chip_info`, allocates one or more `mvs_info` cores, calls the family `chip_init`, then registers a single libsas host with per-core PHY/port arrays.
