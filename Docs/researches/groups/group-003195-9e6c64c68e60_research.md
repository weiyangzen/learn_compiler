## `sources/bpf-next/drivers/scsi/dc395x.c`
- Purpose: legacy PCI SCSI host driver for Tekram DC395/DC315 boards using the TRM-S1040 ASIC; implements PCI probe/remove, EEPROM config handling, SCSI queueing, interrupt-driven phase machine, DMA/PIO data transfer, and error recovery.
- Core runtime objects: `AdapterCtlBlk` owns adapter-global state, EEPROM snapshot, DCB/SRB lists, timers, IRQ/IO resources, and static SRB pool; `DeviceCtlBlk` tracks per target/lun negotiation and queues; `ScsiReqBlk` is the per-command execution object including SG DMA metadata and protocol state.
- Important control flow: `dc395x_init_one()` allocates `Scsi_Host` + `AdapterCtlBlk`, `adapter_init()` claims IO/IRQ, reads/checks EEPROM, allocates SG backing pages, initializes chip/host, then `scsi_add_host()` and `scsi_scan_host()`. I/O enters via `dc395x_queue_command_lck()`, becomes an SRB through `build_srb()`, is scheduled by `send_srb()` / `waiting_process_next()`, and is driven by `dc395x_interrupt()` through `dc395x_handle_interrupt()`.
- SCSI protocol engine: phase dispatch tables `dc395x_scsi_phase0[]` / `dc395x_scsi_phase1[]` split “pre-handle current phase” and “start next transfer”. Negotiation support is built around `build_sdtr()`, `build_wdtr()`, `msgin_set_sync()`, `msgin_set_wide()`, and `set_xfer_rate()`.
- Configuration surface: module params `safe`, `adapter_id`, `max_speed`, `dev_mode`, `adapter_mode`, `tags`, `reset_delay`; helpers `set_safe_settings()`, `fix_settings()`, `eeprom_override()` merge module overrides with EEPROM defaults.
- DMA/data path: `build_srb()` maps command SGs with `scsi_dma_map()` and builds hardware SG list into `segment_x`; `data_io_transfer()` programs TRM_S1040 DMA/SCSI registers; small tail transfers use PIO (`DC395x_LASTPIO == 4`); cleanup is centralized in `cleanup_after_transfer()`.
- Reset/error handling: `dc395x_eh_abort()` only removes commands from waiting list; in-flight abort is unimplemented. `dc395x_eh_bus_reset()` performs full chip/bus reset, reinitializes registers, clears queues via `doing_srb_done()`, then restarts scheduling.
- Dependencies: Linux PCI, timer, DMA-mapping, SCSI midlayer, SPI transport message helpers (`spi_populate_sync_msg`, `spi_populate_width_msg`), and the register/flag definitions from `dc395x.h`.
- Integration role: classic low-level SCSI HBA driver that supplies a `scsi_host_template`, owns bus scanning/device bookkeeping, and exposes debug state through `dc395x_show_info()`.
- Risks: heavy manual state machine and raw register sequencing; frequent comments suggest hardware errata and workaround-driven behavior. `doing_srb_done()` calls `scsi_done(cmd)` for waiting-queue entries even while iterating `p`, which looks suspicious. `adapter_init_params()` links `srb_count - 1` entries into the free list, leaving one static SRB reserved as `tmp_srb`. Several paths rely on timers to recover from missed hardware interrupts.
- Study notes: read together with `dc395x.h`; map the lifecycle `queuecommand -> build_srb -> start_scsi -> interrupt phase handlers -> disconnect/reselect -> srb_done`; pay special attention to SG residue adjustment (`sg_update_list`) and sense-buffer remapping (`request_sense`, `pci_unmap_srb_sense`).

## `sources/bpf-next/drivers/scsi/dc395x.h`
- Purpose: shared hardware/software contract for `dc395x.c`: adapter limits, SRB/DCB state bits, ASIC register offsets, bitfields, SCSI mode values, and inquiry layout definitions.
- Important limits/config: `DC395x_MAX_SRB_CNT=63`, `DC395x_MAX_SG_TABLESIZE=64`, `DC395x_MAX_SG_LISTENTRY=64`, `DC395x_MAX_CAN_QUEUE=63`, `DC395x_SEL_TIMEOUT=153`, `DC395x_MAX_RETRIES=3`.
- Driver state definitions: SRB state flags (`SRB_*`), adapter flags (`RESET_*`), target negotiation flags (`SYNC_NEGO_*`, `WIDE_NEGO_*`, `EN_TAG_QUEUEING`), device-mode bits from NVRAM (`NTC_*`), and adapter NVRAM bits (`NAC_*`).
- Hardware ABI: exhaustive TRM-S1040 register map for SCSI, DMA, and general control blocks, plus bit definitions such as `TRM_S1040_SCSI_STATUS`, `TRM_S1040_SCSI_COMMAND`, `TRM_S1040_DMA_COMMAND`, `TRM_S1040_GEN_CONTROL`.
- Protocol helpers: `struct ScsiInqData` and inquiry byte masks let the driver infer sync/wide/tag capabilities from standard INQUIRY data.
- Integration role: centralizes constants so the C file can program hardware symbolically instead of using magic numbers.
- Risks: mixed legacy naming and comments; some definitions duplicate generic SCSI concepts, increasing chance of drift or misread semantics. Several comments imply incomplete certainty about hardware behavior.
- Study notes: this file is the quickest route to understanding register programming in `dc395x.c`; track `PH_*`, `SCMD_*`, `DMACMD_*`, and `NTC_*` first.

## `sources/bpf-next/drivers/scsi/device_handler/Kconfig`
- Purpose: Kconfig menu for optional SCSI device handlers used mainly by multipath/failover setups.
- Important symbols: top-level `SCSI_DH`; per-handler tristates `SCSI_DH_RDAC`, `SCSI_DH_HP_SW`, `SCSI_DH_EMC`, `SCSI_DH_ALUA`.
- Dependencies: all handlers depend on `SCSI_DH && SCSI`.
- Integration role: controls whether the device-handler modules under `drivers/scsi/device_handler/` are built and available for registration with the SCSI device-handler framework.
- Risks: no default enablement; systems relying on array-specific failover need explicit config selection.
- Study notes: this file is purely build/config gating; behavior lives in the corresponding `.c` modules.

## `sources/bpf-next/drivers/scsi/device_handler/Makefile`
- Purpose: build wiring for SCSI device-handler modules.
- Important mappings: `CONFIG_SCSI_DH_RDAC -> scsi_dh_rdac.o`, `CONFIG_SCSI_DH_HP_SW -> scsi_dh_hp_sw.o`, `CONFIG_SCSI_DH_EMC -> scsi_dh_emc.o`, `CONFIG_SCSI_DH_ALUA -> scsi_dh_alua.o`.
- Integration role: ties Kconfig selections to concrete objects compiled into the kernel or modules.
- Risks: none beyond standard Kbuild selection.
- Study notes: useful only to confirm module names and config linkage.

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_alua.c`
- Purpose: generic SPC-3 ALUA device handler that discovers target port groups, tracks their access states, submits RTPG/STPG, and cooperates with multipath path activation.
- Core objects: `alua_port_group` is the shared per-TPG state/cache with kref, RCU-managed device list, delayed RTPG work, and access-state fields; `alua_dh_data` is per-device attachment state; `alua_queue_data` stores pending activation callbacks.
- Important flows: `alua_bus_attach()` allocates handler data and calls `alua_initialize()`, which checks TPGS mode and VPD 0x83, then associates the device with a shared `alua_port_group`. Runtime checks use `alua_check()` / `alua_rtpg_queue()` to schedule `alua_rtpg_work()`, which sequences `alua_tur()`, `alua_rtpg()`, and optionally `alua_stpg()`.
- Key commands: `submit_rtpg()` issues `MAINTENANCE_IN / REPORT TARGET GROUPS`; `submit_stpg()` issues `MAINTENANCE_OUT / SET TARGET GROUPS`.
- State handling: translates ALUA states into path availability in `alua_prep_fn()` and updates `sdev->access_state` for all devices in a port group when RTPG results arrive.
- Concurrency model: global `port_group_list` under `port_group_lock`; per-port-group `lock`; RCU for `dh_list` traversal and `h->pg`; workqueue `kaluad_wq` handles asynchronous failover/check activity.
- Integration role: registers a `scsi_device_handler` named `"alua"` and plugs into multipath via `.prep_fn`, `.check_sense`, `.activate`, `.rescan`, `.set_params`.
- Risks: intricate lock/RCU/refcount interplay; correctness depends on pairing `kref_get`/`kref_put`, `scsi_device_get`/`put`, and delayed-work ownership. Shared port-group state means bugs affect multiple paths simultaneously. RTPG parsing assumes device descriptors are well-formed but contains defensive retries and fallback for broken extended-header implementations.
- Study notes: start with `alua_rtpg_work()` because it is the execution hub; then read `alua_rtpg()` for protocol semantics and `alua_check_sense()` for how SCSI sense feeds state transitions.

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_emc.c`
- Purpose: array-specific device handler for EMC CLARiiON AX/CX/FC family, using vendor VPD data plus MODE SELECT “trespass” commands to move ownership between storage processors.
- Core state: `clariion_dh_data` stores flags for short-vs-long trespass and honoring reservations, a shared I/O buffer, and per-path ownership/default-SP/current-SP metadata.
- Discovery/config: `clariion_std_inquiry()` parses standard inquiry/model information to decide between short and long trespass formats; `clariion_send_inquiry()` fetches VPD page `0xC0` and `parse_sp_info_reply()` extracts failover mode, SP ownership, preferred path, and access state.
- Activation path: `clariion_activate()` refreshes inquiry state, short-circuits if already owned, else calls `send_trespass_cmd()` and then re-reads inquiry status.
- Error handling: `trespass_endio()` interprets sense data for copy-in-progress and non-disruptive upgrade cases as temporary busy; `clariion_check_sense()` treats passive-path `NOT READY 04/03` and some unit attentions as expected multipath behavior.
- Integration role: exposes handler `"emc"` via `scsi_register_device_handler`; `clariion_prep_fn()` blocks I/O on non-owned paths by returning `BLK_STS_IOERR`.
- Dependencies: SCSI DH framework, standard inquiry buffer already present in `sdev->inquiry`, vendor VPD page `0xC0`.
- Risks: much behavior depends on vendor-specific VPD layout offsets (`buffer[28]`, `buffer[48]`, etc.), so malformed firmware responses would be hard to diagnose. `long_trespass` and `short_trespass` arrays are mutated in place before send, so callers rely on single-threaded use per invocation pattern.
- Study notes: understand the distinction between discovery (`parse_sp_model`, `parse_sp_info_reply`) and activation (`send_trespass_cmd`); this module is comparatively linear.

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_hp_sw.c`
- Purpose: minimal handler for older HP/Compaq MSA active/passive arrays where passive paths return `NOT READY 04/02` and are activated with `START STOP UNIT`.
- Core state: `hp_sw_dh_data` tracks `path_state`, retry limits, and bound `sdev`.
- Main logic: `hp_sw_tur()` sends TEST UNIT READY and classifies path as active or passive via `tur_done()`; `hp_sw_activate()` reruns TUR and, if passive, sends `hp_sw_start_stop()`.
- Request gating: `hp_sw_prep_fn()` rejects I/O on non-active paths.
- Error/retry behavior: `hp_sw_start_stop()` treats `NOT READY 04/03` as a retryable switch-over-in-progress condition; TUR allows unlimited retries for `UNIT ATTENTION` using `scsi_failures`.
- Integration role: registers handler `"hp_sw"` with attach/detach/activate/prep hooks.
- Dependencies: SCSI DH framework and specific sense-code semantics from this storage family.
- Risks: extremely device-specific and intentionally simplistic; it does not maintain asynchronous background state, so correctness depends on synchronous command outcomes and the array’s sense behavior.
- Study notes: easiest file in the set; read as a compact example of a SCSI device handler.

## `sources/bpf-next/drivers/scsi/device_handler/scsi_dh_rdac.c`
- Purpose: device handler for LSI/Engenio/NetApp E-Series RDAC arrays, including controller discovery, ownership checks, and queued MODE SELECT failover for one or more LUNs.
- Core objects: `rdac_controller` is shared per array/controller/host and owns the mode-select work item plus shared failover queue; `rdac_dh_data` is per-device path state; `rdac_queue_data` holds pending activation callbacks.
- Discovery path: `get_lun_info()` parses VPD `0xC8` to identify array and LUN; `initialize_controller()` parses VPD `0xC4` to determine controller slot and attach to a shared `rdac_controller`; `check_ownership()` parses VPD `0xC9` for mode, ownership, and preferred path; `set_mode_select()` uses VPD `0xC2` to choose MODE SELECT(6) vs MODE SELECT(10).
- Failover path: `rdac_activate()` decides if ownership transfer is needed based on mode and preference, then `queue_mode_select()` batches requests onto controller-local work `send_mode_select()`. `rdac_failover_get()` builds the appropriate page 0x2c payload with LUN bitmap.
- Concurrency model: controller registry `ctlr_list` under `list_lock`; failover serialization via per-controller ordered work and `ms_lock`; RCU protects `dh_list` during access-state propagation.
- Request/sense handling: `rdac_prep_fn()` blocks passive paths; `rdac_check_sense()` recognizes several RDAC-specific transition conditions and ownership-loss errors.
- Integration role: registered device handler `"rdac"` for multipath stacks using E-Series/Engenio semantics.
- Risks: heavy reliance on vendor VPD page formats and magic ASC/ASCQ values. Shared-controller work batching is efficient but makes lifecycle/refcount handling subtle, especially around detach while work is queued. `release_controller()` removes from global list without its own locking, expecting callers to hold `list_lock`.
- Study notes: study the four VPD pages (`C2/C4/C8/C9`) first; then read `send_mode_select()` to see how per-LUN activation requests are coalesced.

## `sources/bpf-next/drivers/scsi/dmx3191d.c`
- Purpose: low-level PCI SCSI host driver for the Domex DMX3191D card, implemented as a thin wrapper around the generic NCR5380 core.
- Key pattern: defines `NCR5380_read`/`NCR5380_write` macros and no-op DMA hooks, then directly includes `NCR5380.h` and `NCR5380.c` to instantiate a board-specific driver.
- Probe/remove flow: `dmx3191d_probe_one()` enables PCI, reserves an 8-byte IO region, allocates a `Scsi_Host` with `NCR5380_hostdata`, sets `hostdata->base`, initializes the NCR5380 core, adds/scans the host, and intentionally uses `NO_IRQ`; `dmx3191d_remove_one()` undoes this state.
- Important config: `dmx3191d_driver_template` sets `queuecommand`, abort/reset handlers, `can_queue=32`, `this_id=7`, `cmd_size=sizeof(struct NCR5380_cmd)`.
- Dependencies: PCI layer plus the generic NCR5380 implementation.
- Integration role: board glue that adapts generic 5380 logic to this specific PCI card.
- Risks: includes a `.c` file as a template mechanism, which is conventional for this legacy subsystem but makes local behavior partly opaque without reading NCR5380 sources. No IRQ support means purely polled/legacy operation and likely poor performance.
- Study notes: treat this as configuration scaffolding; the substantive protocol behavior is in the shared NCR5380 code not shown here.

## `sources/bpf-next/drivers/scsi/elx/Kconfig`
- Purpose: Kconfig entry for Broadcom/Emulex `efct` Fibre Channel target driver.
- Important symbol: `SCSI_EFCT` tristate.
- Dependencies/selects: requires `PCI`, `SCSI`, `TARGET_CORE`, `SCSI_FC_ATTRS`; selects `CRC_T10DIF`.
- Integration role: gates building the target-mode FC stack under `drivers/scsi/elx/`.
- Risks: target-mode only; enabling requires several storage-target subsystems.
- Study notes: this is build metadata; runtime architecture is in `efct_driver.c` and companion objects.

## `sources/bpf-next/drivers/scsi/elx/Makefile`
- Purpose: Kbuild aggregation for the `efct` driver and its internal libraries.
- Important composition: `efct.o` is linked from transport-facing objects under `efct/`, protocol/library code under `libefc/`, and SLI-4 implementation `libefc_sli/sli4.o`.
- Integration role: shows that `efct` is a multi-object driver split into hardware, transport, target, unsolicited-event, and library layers.
- Risks: comment header uses nonstandard commented SPDX formatting, but object wiring itself is straightforward.
- Study notes: this file is a roadmap to the subsystem split even without opening the other source files.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_driver.c`
- Purpose: top-level PCI driver and device lifecycle manager for Broadcom/Emulex `efct` Fibre Channel target adapters.
- Driver-wide setup: `efct_device_init()` initializes target-server infrastructure and FC transport registration; `efct_init()` then registers the PCI driver. Shutdown reverses those steps.
- Important callbacks/template: `efct_libefc_templ` supplies mailbox, ELS/BLS send, nport/node, and sequence-free hooks into the `libefc` core.
- Device lifecycle: `efct_pci_probe()` enables the PCI function, sets MWI, claims BARs, allocates `struct efct`, maps MMIO bars, configures DMA mask, asks hardware how many interrupts it needs via `efct_device_interrupts_required()`, sets up MSI-X threads, then calls `efct_device_attach()`.
- Attach path: `efct_device_attach()` fills identification/logging defaults, allocates and initializes the transport (`efct_xport_*`), configures `libefc` in `efct_efclib_config()`, enables MSI-X IRQs, marks the device attached, and optionally starts firmware-update flow.
- Firmware path: `efct_request_firmware_update()` loads `<model>.grp`, compares current firmware revision against `struct efct_hw_grp_hdr`, streams the image through `efct_firmware_write()`, and may call `efct_fw_reset()` based on returned change status.
- Interrupts: threaded-only IRQ model using `request_threaded_irq(..., NULL, efct_intr_thread, IRQF_ONESHOT, ...)`; handler calls `efct_hw_process()` with a time budget.
- Error recovery: PCI AER hooks (`efct_pci_io_error_detected`, `efct_pci_io_slot_reset`, `efct_pci_io_resume`) detach/rebuild the device around channel errors and slot reset.
- Dependencies: internal `efct_hw`, `efct_xport`, `efct_scsi`, `efct_unsol`, `libefc`, Linux firmware loader, PCI/MSI-X/DMA APIs.
- Integration role: orchestrator between PCI/hardware, libefc protocol engine, and FC target-side SCSI transport.
- Risks: several detach/reattach paths are reused across normal probe/remove, firmware reset, and PCI AER; robustness depends on those being idempotent. BAR mapping simply walks MEM resources and packs them into `efct->reg[]`, so consumers must know that compacted indexing. Firmware update occurs during attach if `efct_req_fw_upgrade` is true, which may add probe-time latency and failure modes.
- Study notes: read in order `efct_pci_probe()`, `efct_device_attach()`, `efct_efclib_config()`, then the firmware and AER helpers; many subsystem details are delegated to other files not included here.

## `sources/bpf-next/drivers/scsi/elx/efct/efct_driver.h`
- Purpose: local public header for the `efct` driver’s top-level object model and constants.
- Key definitions: driver identity (`EFCT_DRIVER_NAME`, `EFCT_DRIVER_VERSION`), default filter string, ISR time budget, SGL/watermark constants, PCI BAR/interrupt limits, and firmware-write buffer size.
- Main structs: `efct_intr_context` couples interrupt vector index to `struct efct`; `struct efct` is the central per-adapter object containing PCI/MMIO handles, MSI-X state, transport/library/hardware objects, target settings, path lookup xarray, and debugfs/session metadata; `efct_fw_write_result` carries async firmware-write completion state.
- Dependencies: pulls in shared `efc_common.h`, `efclib.h`, and local `efct_hw.h`, `efct_io.h`, `efct_xport.h`.
- Integration role: binds together hardware, libefc, and target-facing layers through one common adapter structure used throughout the subsystem.
- Risks: `struct efct` is large and cross-layer, so ownership boundaries are broad; changes here ripple widely. `MAX_PCI_INTERRUPTS` statically caps `intr_context[]` at 16, so hardware/`efct_hw_setup()` must stay within that bound.
- Study notes: use this header to decode fields touched in `efct_driver.c`; it is the quickest map of what the rest of the efct subsystem likely contains.
