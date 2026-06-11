## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sas_transport.c`
- Purpose: implements the SmartPQI SAS transport glue for libsas/scsi_transport_sas: SAS host/node/port/phy object lifecycle, SAS rphy creation for discovered devices, enclosure/bay lookup, and SMP passthrough via BSG.
- Important symbols/deps: `pqi_alloc_sas_node/port/phy`, `pqi_add_sas_host`, `pqi_add_sas_device`, `pqi_find_device_by_sas_rphy`, `pqi_sas_smp_handler`, and exported `pqi_sas_transport_functions`; depends on SAS core alloc/add/delete APIs, `ctrl_info->scsi_device_list`, and SmartPQI device metadata such as `device_type`, `wwid`, `box_index`, and `phys_connector`.
- Risks/study notes: many PHY ops are stubs returning success or `-EINVAL`, so transport support is intentionally partial; `pqi_sas_smp_handler()` allocates `smp_buf` but never visibly frees it; `pqi_build_csmi_smp_passthru_buffer()` copies request data using `job->reply_payload.sg_cnt`, which is worth verifying against intended request SG usage; `pqi_free_sas_port()` has no visible explicit `rphy` teardown, so rphy lifetime should be checked in surrounding code.

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sis.c`
- Purpose: legacy SIS mailbox/doorbell control path for SmartPQI controllers, covering controller readiness polling, synchronous SIS commands, PQI capability discovery, base-structure initialization, interrupt-mode doorbells, shutdown/reset/kdump signaling, and firmware triage/controller logging waits.
- Important symbols/deps: `sis_send_sync_cmd`, `sis_get_ctrl_properties`, `sis_get_pqi_capabilities`, `sis_init_base_struct_addr`, `sis_set_doorbell_bit`, `sis_wait_for_ctrl_ready*`, and `sis_verify_structures`; depends on MMIO register block fields under `ctrl_info->registers`, DMA mapping for `struct sis_base_struct`, and compile-time layout validation with `BUILD_BUG_ON`.
- Risks/study notes: polling paths block with sleep loops and long timeouts by design; `sis_send_sync_cmd()` masks interrupts but does not visibly restore them here, so interrupt reenable is handled elsewhere; all firmware protocol fields are ABI-sensitive, and `sis_verify_structures()` is the main visible safeguard.

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sis.h`
- Purpose: public SIS interface header for the SmartPQI driver subset, exposing controller-management entry points and the tunable `sis_ctrl_ready_timeout_secs`.
- Important symbols/deps: readiness helpers, capability fetchers, interrupt/shutdown/reset helpers, kdump/logging APIs, and `sis_verify_structures()`; all functions operate on `struct pqi_ctrl_info`.
- Risks/study notes: this file is thin but important as the contract boundary between core driver code and the SIS MMIO/protocol implementation.

## `sources/bpf-next/drivers/scsi/sni_53c710.c`
- Purpose: small platform driver that binds an SNI RM NCR53c710 SCSI controller to the generic `53c700` core.
- Important symbols/deps: `snirm710_probe`, `snirm710_driver_remove`, `snirm710_template`; depends on platform resources, `NCR_700_detect`, `NCR_700_intr`, `NCR_700_release`, IRQ setup, and MMIO mapping of a fixed 0x100-byte region.
- Risks/study notes: probe collapses most failures to `-ENODEV`, so original error causes are lost; `dma_set_mask()` return is ignored; ownership is straightforward but tightly coupled to the legacy NCR core.

## `sources/bpf-next/drivers/scsi/snic/Makefile`
- Purpose: build manifest for the Cisco SNIC driver objects.
- Important symbols/deps: `CONFIG_SCSI_SNIC` builds the core object list; `CONFIG_SCSI_SNIC_DEBUG_FS` adds `snic_debugfs.o` and `snic_trc.o`.
- Risks/study notes: useful map of module composition; debug/trace support is compile-time optional and changes the available observability paths.

## `sources/bpf-next/drivers/scsi/snic/cq_desc.h`
- Purpose: defines the generic 16-byte completion queue descriptor format and decode helper shared by SNIC/vNIC completion rings.
- Important symbols/deps: `struct cq_desc`, `enum cq_desc_types`, bit masks/shifts, and `cq_desc_dec()`; depends on little-endian fields and `rmb()` to honor hardware’s “color bit written last” contract.
- Risks/study notes: the memory barrier is central to correctness; any consumer that bypasses `cq_desc_dec()` risks stale descriptor reads.

## `sources/bpf-next/drivers/scsi/snic/cq_enet_desc.h`
- Purpose: thin type wrapper for Ethernet-style WQ completion descriptors.
- Important symbols/deps: `struct cq_enet_wq_desc` and `cq_enet_wq_desc_dec()` delegating to `cq_desc_dec()`.
- Risks/study notes: no new logic; mainly preserves descriptor typing for callers and ring allocation.

## `sources/bpf-next/drivers/scsi/snic/snic.h`
- Purpose: central SNIC driver header defining driver identity, logging, command state/flag bits, major data structures (`struct snic`, `struct snic_global`, `struct snic_fw_info`), and cross-file function declarations.
- Important symbols/deps: `CMD_*` accessors for per-command private state, extensive IO/reset/abort flag bits, queue/count constants, interrupt indexes, and the cacheline-partitioned layout of `struct snic`; depends on discovery, IO, resource, tracing, stats, and vNIC headers.
- Risks/study notes: state management is spread across many bit flags and multiple locks (`snic_lock`, `io_req_lock[]`, `spl_cmd_lock`, `wq_lock[]`), so correctness depends on consistent lock/flag discipline across the whole module.

## `sources/bpf-next/drivers/scsi/snic/snic_attrs.c`
- Purpose: exposes per-host sysfs attributes for symbolic name, driver state, driver version, and link state.
- Important symbols/deps: `snic_show_*` helpers, `DEVICE_ATTR(...)`, and exported `snic_host_groups`; depends on `class_to_shost()`, `shost_priv()`, `snic_get_state()`, and `svnic_dev_link_status()`.
- Risks/study notes: `snic_show_state()` indexes `snic_state_str` directly instead of using `snic_state_to_str()`, so out-of-range state values would be unsafe; `link_state` refreshes from hardware only for DAS mode, otherwise it reports cached state.

## `sources/bpf-next/drivers/scsi/snic/snic_ctl.c`
- Purpose: host/firmware control-plane logic for SNIC, mainly exchange-version request/response handling and a placeholder link-event worker.
- Important symbols/deps: `snic_ver_enc`, `snic_queue_exch_ver_req`, `snic_io_exch_ver_cmpl_handler`, `snic_get_conf`, and `snic_handle_link`; depends on request allocation/queueing from `snic_io.c`, on-wire structs from `snic_fwint.h`, and firmware-populated capability fields copied into `snic->fwinfo` and `shost`.
- Risks/study notes: `snic_handle_link()` is intentionally unfinished (`SNIC_ASSERT_NOT_IMPL(1)`); version encoding assumes dotted-quad strings and returns `-1` on invalid input; `snic_get_conf()` retries around firmware init races and is a key early-boot handshake.

## `sources/bpf-next/drivers/scsi/snic/snic_debugfs.c`
- Purpose: debugfs plumbing for global trace/stats roots, per-host stats display/reset, and trace-buffer readout.
- Important symbols/deps: `snic_debugfs_init/term`, `snic_stats_debugfs_init/remove`, `snic_stats_show`, trace `seq_operations`, and reset-stats file ops; depends on `snic_glob`, `struct snic_stats`, trace helpers, and debugfs/seq_file APIs.
- Risks/study notes: debugfs creation failures are not checked; stats reset uses a mix of atomics and raw `memset()` on nested structs, so concurrent updates can race with user-triggered reset; this file is diagnostic-only but touches live counters.

## `sources/bpf-next/drivers/scsi/snic/snic_disc.c`
- Purpose: discovery path for firmware-reported targets: queue report-targets requests, create/delete `snic_tgt` devices, schedule SCSI scans, and handle discovery restarts.
- Important symbols/deps: `snic_queue_report_tgt_req`, `snic_report_tgt_cmpl_handler`, `snic_tgt_create`, `snic_handle_tgt_disc`, `snic_disc_start`, `snic_tgt_del_all`; depends on firmware target lists (`struct snic_tgt_id`), DMA-mapped response buffers, the global ordered workqueue, and SCSI target/device APIs.
- Risks/study notes: discovery is asynchronous and stateful (`disc.state`, `req_cnt`, `rtgt_*`), so restart behavior under repeated events is worth tracing; response-buffer ownership moves between ISR/completion context and workqueue context; target teardown blocks/unblocks SCSI targets and aborts outstanding IO before removing the device.

## `sources/bpf-next/drivers/scsi/snic/snic_disc.h`
- Purpose: declarations and state structures for discovery and SNIC target objects.
- Important symbols/deps: `struct snic_disc`, `struct snic_tgt`, `enum snic_disc_state`, `enum snic_tgt_state`, and conversion helpers like `starget_to_tgt()` and `snic_tgt_chkready()`.
- Risks/study notes: `struct snic_tgt_priv` contains `char *name[SNIC_TGT_NAM_LEN]`, which is an array of pointers rather than a char buffer and looks suspicious; `disc_timeout` and callback fields are declared but not exercised in the visible subset.

## `sources/bpf-next/drivers/scsi/snic/snic_fwint.h`
- Purpose: SNIC host/firmware wire protocol definition for requests, completions, event notifications, command/status enums, and header encode/decode helpers.
- Important symbols/deps: `enum snic_io_type`, `enum snic_io_status`, `struct snic_io_hdr`, `struct snic_host_req`, `struct snic_fw_req`, request/response payload structs, `snic_io_hdr_enc/dec`, and color-bit helpers.
- Risks/study notes: this is ABI-critical; use of `ulong` inside `struct snic_io_hdr` and `struct snic_host_req` makes message layout host-word-size dependent, which matches the driver’s x86_64 focus but is still a portability constraint; `VERIFY_REQ_SZ`/`VERIFY_CMPL_SZ` are empty, so visible compile-time size enforcement is missing here.

## `sources/bpf-next/drivers/scsi/snic/snic_io.c`
- Purpose: low-level work-queue submission/completion handling, request-object allocation/free, untagged-request tracking, and descriptor debug dumping.
- Important symbols/deps: `snic_wq_cmpl_handler`, `snic_queue_wq_desc`, `snic_req_init/free`, `snic_handle_untagged_req`, `snic_free_all_untagged_reqs`, `snic_release_untagged_req`, `snic_pci_unmap_rsp_buf`; depends on vNIC WQ/CQ services, mempools, DMA mapping, and SNIC stats/tracing.
- Risks/study notes: multiqueue is explicitly unimplemented (`BUILD_BUG_ON(SNIC_WQ_MAX > 1)` and shared `fw.actv_reqs` accounting); untagged-request freeing has special `in_remove` behavior that relies on global cleanup; debug decode paths assume valid context pointers in descriptors.

## `sources/bpf-next/drivers/scsi/snic/snic_io.h`
- Purpose: request-buffer and SG-list layout definitions shared by IO/control paths.
- Important symbols/deps: `struct snic_sg_desc`, request-cache types, `struct snic_internal_io_state`, `enum snic_ioreq_state`, `struct snic_req_info`, and pointer-conversion macros `rqi_to_req`, `req_to_rqi`, `req_to_sgl`.
- Risks/study notes: `snic_req_info` alignment is described in comments but not statically asserted; `snic_internal_io_state.rqi` is typed as `char *`, so many call sites cast through macros.

## `sources/bpf-next/drivers/scsi/snic/snic_isr.c`
- Purpose: MSI-X interrupt handlers and interrupt setup/teardown for SNIC.
- Important symbols/deps: `snic_isr_msix_wq`, `snic_isr_msix_io_cmpl`, `snic_isr_msix_err_notify`, `snic_request_intr`, `snic_free_intr`, `snic_set_intr_mode`, `snic_clear_intr_mode`; depends on PCI MSI-X vectors, vNIC interrupt credit APIs, and higher-level WQ/FW CQ handlers.
- Risks/study notes: only MSI-X is supported in visible code; `snic_clear_intr_mode()` sets the vNIC mode to `INTX` after freeing vectors even though the driver does not operate in INTX mode, so treat that as state bookkeeping rather than a supported runtime mode.

## `sources/bpf-next/drivers/scsi/snic/snic_main.c`
- Purpose: module entry/exit and PCI probe/remove path for the full SNIC HBA, including PCI enablement, vNIC discovery, queue/resource setup, mempool/cache creation, interrupt bring-up, firmware handshake, SCSI host registration, discovery start, and unwind/remove cleanup.
- Important symbols/deps: `snic_probe`, `snic_remove`, `snic_add_host`, `snic_cleanup`, `snic_global_data_init/cleanup`, `snic_host_template`, module parameters `snic_log_level` and `snic_max_qdepth`; depends on nearly every other SNIC/vNIC component.
- Risks/study notes: this is the integration hub and the most important file for lifecycle study; error unwinding is long and stateful; the module only warns/taints on non-`x86_64` instead of refusing load, which matches the host-size assumptions visible in protocol structs.

## `sources/bpf-next/drivers/scsi/snic/snic_res.c`
- Purpose: fetches vNIC configuration from firmware and allocates/initializes WQ/CQ/interrupt resources.
- Important symbols/deps: `snic_get_vnic_config`, `snic_get_res_counts`, `snic_alloc_vnic_res`, `snic_free_vnic_res`, `snic_log_q_error`; depends on `svnic_dev_spec()`, resource counts from BAR discovery, and WQ/CQ/interrupt alloc/init helpers.
- Risks/study notes: config values are clamped to firmware-defined min/max ranges before use; resource topology is strongly assumed (`cq_count == 2 * wq_count`, single WQ in the rest of the driver), so hardware variation would need broader refactoring.

## `sources/bpf-next/drivers/scsi/snic/snic_res.h`
- Purpose: inline builders for SNIC SCSI IO (`ICMND`) and task-management (`ITMF`) requests plus the WQ Ethernet descriptor posting helper.
- Important symbols/deps: `snic_icmnd_init`, `snic_itmf_init`, `snic_queue_wq_eth_desc`; depends on protocol structs from `snic_fwint.h` and descriptor helpers from `wq_enet_desc.h`.
- Risks/study notes: callers must provide bounded `cdb_len`, valid LUN bytes, and mapped SG/sense addresses; `snic_get_vnic_resources_size()` is declared here but not defined in the visible subset.

## `sources/bpf-next/drivers/scsi/snic/snic_scsi.c`
- Purpose: core SCSI datapath and error handling: queueing normal IO, decoding firmware completions, implementing abort/device-reset/host-reset flows, and forcing cleanup on reset/shutdown/target removal.
- Important symbols/deps: `snic_queuecommand`, `snic_issue_scsi_req`, `snic_icmnd_cmpl_handler`, `snic_abort_cmd`, `snic_device_reset`, `snic_reset`, `snic_host_reset`, `snic_shutdown_scsi_cleanup`, `snic_tgt_scsi_abort_io`; depends on per-command private state macros from `snic.h`, request alloc/free from `snic_io.c`, target objects from discovery, and the SNIC firmware protocol.
- Risks/study notes: this file carries most concurrency complexity, with many interleavings between normal completion and TM/reset paths; correctness depends on hashed IO locks, state transitions, and flag bits staying consistent; cleanup paths deliberately synthesize SCSI results like `DID_ERROR` or `DID_TRANSPORT_DISRUPTED` when firmware does not finish outstanding work.

## `sources/bpf-next/drivers/scsi/snic/snic_stats.h`
- Purpose: defines per-host statistics structures and inline counter-update helpers.
- Important symbols/deps: `struct snic_stats` and substructures for IO, abort, reset, firmware, and misc counters; `snic_stats_update_active_ios()` and `snic_stats_update_io_cmpl()`.
- Risks/study notes: counters are mostly `atomic64_t`; `io_cmpl_skip` is a reset-related adjustment knob used to avoid counting already-active IOs incorrectly after a debugfs stats reset.

## `sources/bpf-next/drivers/scsi/snic/snic_trc.c`
- Purpose: in-memory trace-ring implementation backing SNIC debug tracing.
- Important symbols/deps: `snic_get_trc_buf`, `snic_get_trc_data`, `snic_trc_init`, `snic_trc_free`; depends on `snic_glob->trc`, `vzalloc`/`vfree`, spinlocks, and debugfs init/term helpers.
- Risks/study notes: overwrite behavior advances `rd_idx` when the ring wraps and uses `ts == 0` as an in-progress marker; `SNIC_TRC_ENTRY_SZ` is assumed by sizing logic, so struct-size drift would matter.

## `sources/bpf-next/drivers/scsi/snic/snic_trc.h`
- Purpose: public tracing interface and macros, with a debugfs-backed implementation when `CONFIG_SCSI_SNIC_DEBUG_FS` is enabled and a logging fallback otherwise.
- Important symbols/deps: `struct snic_trc_data`, `struct snic_trc`, `snic_trace()`, `SNIC_TRC`, `SNIC_TRC_CMD`, `SNIC_TRC_CMD_STATE_FLAGS`.
- Risks/study notes: trace records store raw function-name pointers and kernel values, so output is runtime-specific and not a stable external format; the packed trace entry is intended to be 64 bytes but there is no visible static assert.

## `sources/bpf-next/drivers/scsi/snic/vnic_cq.c`
- Purpose: alloc/init/clean helpers for generic vNIC completion queues.
- Important symbols/deps: `svnic_cq_alloc`, `svnic_cq_init`, `svnic_cq_clean`, `svnic_cq_free`; depends on resource discovery via `svnic_dev_get_res()` and descriptor-ring allocation from `vnic_dev.c`.
- Risks/study notes: CQ programming is pure MMIO register setup; correctness relies on the control-structure layout in `vnic_cq.h` matching hardware.

## `sources/bpf-next/drivers/scsi/snic/vnic_cq.h`
- Purpose: generic completion-queue control/register layout plus the core CQ service loop.
- Important symbols/deps: `struct vnic_cq_ctrl`, `struct vnic_cq`, and `svnic_cq_service()`; depends on `cq_desc_dec()` color-bit semantics and vNIC descriptor rings.
- Risks/study notes: callers commonly pass `-1` for `work_to_do`, which becomes “effectively unlimited” because the parameter is unsigned; servicing logic assumes color toggles only on ring wrap.

## `sources/bpf-next/drivers/scsi/snic/vnic_cq_fw.h`
- Purpose: SNIC-specific firmware-completion CQ service loop over `struct snic_fw_req` entries.
- Important symbols/deps: `vnic_cq_fw_service()` and `snic_color_dec()` from the firmware ABI header.
- Risks/study notes: same ring/color ordering assumptions as generic CQ servicing apply here; this is the bridge between firmware CQ memory and `snic_io_cmpl_handler()`.

## `sources/bpf-next/drivers/scsi/snic/vnic_dev.c`
- Purpose: vNIC device abstraction: BAR resource discovery, descriptor-ring allocation, devcmd2 transport, cached notify/stats/fw-info buffers, device open/init/enable/disable, and link-state reads.
- Important symbols/deps: `struct vnic_dev`, `vnic_dev_discover_res`, `_svnic_dev_cmd2`, `svnic_dev_alloc_desc_ring`, `svnic_dev_notify_set`, `svnic_dev_alloc_discover`, `svnic_dev_cmd_init`; depends on BAR resource headers, DMA-coherent rings, devcmd enums/structs, WQ support, and MMIO accessors.
- Risks/study notes: resource discovery is tightly coupled to the BAR header ABI and fixed resource types/strides; devcmd2 uses polling with `udelay()` for completions; this file owns much of the binary/ABI-sensitive plumbing for SNIC.

## `sources/bpf-next/drivers/scsi/snic/vnic_dev.h`
- Purpose: public vNIC device API and descriptor-ring definitions.
- Important symbols/deps: `struct vnic_dev_bar`, `struct vnic_dev_ring`, interrupt-mode enum, and exported alloc/cmd/notify/link/resource helpers; includes fallback `readq`/`writeq` for platforms lacking them.
- Risks/study notes: the compatibility `readq`/`writeq` helpers assume 32-bit split accesses are valid for the target MMIO layout.

## `sources/bpf-next/drivers/scsi/snic/vnic_devcmd.h`
- Purpose: defines the vNIC devcmd/devcmd2 command encoding, command numbers, status/error enums, notify structures, firmware-info structures, and result-ring layout.
- Important symbols/deps: `_CMDC*` encoding macros, `enum vnic_devcmd_cmd`, `struct vnic_devcmd`, `struct vnic_devcmd2`, `struct devcmd2_result`, and `struct vnic_devcmd_notify`.
- Risks/study notes: this is the main firmware command ABI; command numbers, bit encodings, and result-buffer formats must stay exact; `CMD_ENABLE` and `CMD_ENABLE_WAIT` intentionally share a numeric command with different wait semantics in software.

## `sources/bpf-next/drivers/scsi/snic/vnic_intr.c`
- Purpose: minimal wrappers for allocating, initializing, cleaning, and freeing interrupt-control resources.
- Important symbols/deps: `svnic_intr_alloc`, `svnic_intr_init`, `svnic_intr_clean`, `svnic_intr_free`; depends on vNIC resource discovery and MMIO interrupt-control layout from `vnic_intr.h`.
- Risks/study notes: very small file; it assumes higher layers manage IRQ registration, masking/unmasking, and vector lifetime.
