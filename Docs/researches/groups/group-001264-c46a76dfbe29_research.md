## `sources/bpf-next/drivers/dma/idxd/irq.c`
Purpose: threaded IRQ and deferred-work path for Intel IDXD/DSA work queues and device-level interrupts. It handles halt/error/perfmon/event-log causes, manages descriptor completion flow, and recovers from interrupt-handle revocation.

Important symbols/configuration:
- `idxd_misc_thread()` is the top-level device interrupt handler for `IDXD_INTCAUSE_OFFSET` cause bits like `IDXD_INTC_ERR`, `IDXD_INTC_HALT_STATE`, `IDXD_INTC_EVL`, `IDXD_INTC_PERFMON_OVFL`, and `IDXD_INTC_INT_HANDLE_REVOKED`.
- `idxd_wq_thread()` is the per-WQ threaded IRQ consumer for submitted kernel descriptors, processing `pending_llist` and `work_list`.
- `idxd_halt()`, `idxd_device_reinit()`, and `idxd_device_flr()` implement recovery paths for software reset, FLR, or unrecoverable halt.
- `idxd_int_handle_revoke()` plus `idxd_int_handle_revoke_drain()` manage MSI-X interrupt handle refresh, pausing kernel WQ submissions via `percpu_ref_kill()/reinit()`.
- EVL fault handling is split across `process_evl_entries()`, `process_evl_entry()`, and `idxd_evl_fault_work()`.

Dependencies:
- Heavy coupling to `idxd.h` state objects (`idxd_device`, `idxd_wq`, `idxd_irq_entry`, `idxd_desc`) and `registers.h` MMIO layouts.
- Calls into submission/completion helpers such as `idxd_submit_desc()`, `idxd_desc_complete()`, `idxd_wq_flush_descs()`, `idxd_wq_quiesce()`, `idxd_copy_cr()`, `perfmon_counter_overflow()`.
- Uses kernel workqueues, `llist`, `list_head`, `percpu_ref`, completions, MMIO read/write helpers.

Integration role:
- Bridges hardware interrupt causes into driver state transitions and DMA completion semantics.
- Ensures kernel-submitted descriptors survive transient interrupt-handle churn or are force-aborted cleanly.
- Connects EVL fault records back to user PASID/completion-record state.

Risks:
- Concurrency is subtle around `pending_llist`, `work_list`, and `IDXD_COMP_DESC_ABORT`; correctness depends on exact lock ordering and status conventions.
- `idxd_evl_fault_work()` leaks `fault` if `copy_size == 0` because it returns before `kmem_cache_free()`.
- Recovery paths mutate device/WQ state asynchronously; callers must tolerate descriptors being aborted or WQs quiesced unexpectedly.
- The dedicated-WQ `udelay(100)` ordering assumption is hardware-timing sensitive.

Study notes:
- Read this with `submit.c`; submission paths intentionally enqueue descriptors before ringing hardware so this file can reconcile completions.
- Track the distinction between device-wide causes in `idxd_misc_thread()` and per-WQ descriptor completion in `idxd_wq_thread()`.

## `sources/bpf-next/drivers/dma/idxd/perfmon.c`
Purpose: exposes IDXD hardware performance counters as a Linux perf PMU, including event/filter sysfs format, counter allocation, programming, reads, and overflow handling.

Important symbols/configuration:
- `DEFINE_PERFMON_FORMAT_ATTR(...)` instances define perf userspace encoding: `config` carries event category/event ID, `config1` carries filter fields.
- `perfmon_pmu_event_init/add/start/stop/del/read` form the PMU callback surface.
- `perfmon_validate_group()` simulates scheduling against a fake `idxd_pmu` to reject oversubscribed event groups.
- `perfmon_counter_overflow()` services `OVFSTATUS_REG()` and updates `event->count`.
- `perfmon_pmu_init()` validates `PERFCAP_REG()` capabilities before calling `perf_pmu_register()`.

Dependencies:
- Direct MMIO register programming via macros from `perfmon.h`/`registers.h`: `CNTRCFG_REG`, `CNTRDATA_REG`, `FLTCFG_REG`, `PERFRST_REG`, `OVFSTATUS_REG`, `PERFFRZ_REG`.
- Linux perf core types: `struct pmu`, `struct perf_event`, `hw_perf_event`, group iteration macros.
- Device type distinctions via `idxd->data->type` to name PMUs `dsa%d` or `iax%d`.

Integration role:
- Provides observability for IDXD/IAA hardware through standard perf tooling.
- Tied into interrupt path indirectly: `irq.c` calls `perfmon_counter_overflow()` when the perf overflow interrupt fires.

Risks:
- `skip_filter()` mutates the global `perfmon_format_attrs` array in place; if multiple devices with different filter support coexist, sysfs format exposure is global rather than per-device.
- `perfmon_assign_event()` scans `IDXD_PMU_EVENT_MAX`, while collection uses `n_counters`; mismatch safety depends on hidden struct sizing/constants.
- Counter/filter programming assumes only supported filters are written, but unsupported nonzero filter bits from userspace are silently ignored rather than rejected.

Study notes:
- Separate capability discovery (`perfmon_pmu_init`) from per-event programming (`perfmon_pmu_event_start`).
- The fake-PMU validation path is a good example of avoiding side effects while using the same scheduling logic.

## `sources/bpf-next/drivers/dma/idxd/perfmon.h`
Purpose: local perfmon support header for the IDXD PMU implementation.

Important symbols/configuration:
- Conversion helpers: `event_to_pmu()`, `event_to_idxd()`, `pmu_to_idxd()`.
- Filter/event enums: `enum dsa_perf_events`, `enum filter_enc`.
- Perfmon register macros: `PERFCAP_REG`, `PERFRST_REG`, `OVFSTATUS_REG`, `PERFFRZ_REG`, `FLTCFG_REG`, `CNTRCFG_REG`, `CNTRDATA_REG`, `CNTRCAP_REG`, `EVNTCAP_REG`.
- `DEFINE_PERFMON_FORMAT_ATTR` macro generates sysfs `format/*` attributes.

Dependencies:
- Includes `linux/perf_event.h` and `registers.h`.
- Assumes `struct idxd_pmu` and `struct idxd_device` are defined by `idxd.h`.

Integration role:
- Centralizes PMU MMIO address derivation and sysfs-format boilerplate for `perfmon.c`.

Risks:
- Macros rely on `idxd->perfmon_offset` and register layout being valid; no local guards.
- Format-attribute macro uses `sprintf`, acceptable in sysfs show paths but worth noting.

Study notes:
- This file is mostly ABI surface between perf userspace encodings and hardware register fields.

## `sources/bpf-next/drivers/dma/idxd/registers.h`
Purpose: master register/bitfield description for the IDXD driver family, including device capability/config/state registers, perfmon registers, and EVL layout.

Important symbols/configuration:
- PCI IDs and device versions: `PCI_DEVICE_ID_INTEL_*`, `DEVICE_VERSION_*`.
- MMIO offsets and unions for core blocks: `gen_cap_reg`, `wq_cap_reg`, `group_cap_reg`, `gencfg_reg`, `genctrl_reg`, `gensts_reg`, `cmdsts_reg`, `sw_err_reg`, `evlcfg_reg`, `evl_status_reg`.
- Command opcodes and errors: `enum idxd_cmd`, `enum idxd_cmdsts_err`.
- WQ/group config layout: `union wqcfg`, `struct grpcfg`, offset macros like `WQCFG_OFFSET`, `GRPWQCFG_OFFSET`.
- Perfmon layout: `union idxd_perfcap`, `union idxd_cntrcfg`, `union event_cfg`, `union filter_cfg`.
- EVL entry definitions: `struct __evl_entry`, `struct dsa_evl_entry`, `struct iax_evl_entry`.

Dependencies:
- Includes UAPI `linux/idxd.h`, so some ABI-visible structures/constants come from there.
- Used across `irq.c`, `perfmon.c`, `sysfs.c`, and likely config/probe code not shown.

Integration role:
- This is the hardware contract layer: almost every IDXD source file uses these offsets and unions to encode/decode MMIO and log records.

Risks:
- Packed bitfield unions are hardware-ABI sensitive; endianness/layout assumptions are implicit.
- Macro-heavy addressing can hide unit mismatches; callers must know which offsets are BAR-relative vs perfmon-table-relative.
- `struct __evl_entry` interpretation varies by error code, so misuse can corrupt fault decoding.

Study notes:
- Treat this file as the map for the rest of the IDXD sources.
- The EVL and perfmon sections are especially relevant to `irq.c` and `perfmon.c`.

## `sources/bpf-next/drivers/dma/idxd/submit.c`
Purpose: descriptor allocation, freeing, enqueue retrying, submission, and software abort handling for IDXD work queues.

Important symbols/configuration:
- `idxd_alloc_desc()`/`idxd_free_desc()` manage per-WQ descriptor slots via `sbitmap_queue`.
- `idxd_enqcmds()` implements bounded retry for shared-WQ `ENQCMDS`, controlled by `wq->enqcmds_retries`.
- `idxd_submit_desc()` is the core submission path: validates device state, acquires `wq_active`, populates interrupt handle if `IDXD_OP_FLAG_RCI`, adds to `pending_llist`, issues write barrier, and submits via `iosubmit_cmds512` or `idxd_enqcmds`.
- `llist_abort_desc()` and `list_abort_desc()` perform software abort bookkeeping if submission fails after a descriptor was queued for interrupt completion tracking.

Dependencies:
- Uses `idxd.h` structures and helpers, plus register-level submission primitives from architecture-specific code.
- Cooperates tightly with `irq.c` completion processing on `pending_llist`/`work_list`.

Integration role:
- This is the producer side of the IDXD kernel descriptor lifecycle.
- It establishes the invariants the IRQ thread later depends on: descriptors with RCI are visible in `pending_llist` before doorbell/MMIO submission.

Risks:
- Ordering is critical: adding to `pending_llist` before submission is necessary for completion handling, but failed submission then needs precise abort cleanup.
- `wait_for_completion(&wq->wq_resurrect)` in `idxd_submit_desc()` can stall callers during interrupt-handle refresh.
- `idxd_alloc_desc()` blocks with a fixed wait-state choice `ws = &sbq->ws[0]`; scalability behavior depends on `sbitmap_queue` internals.

Study notes:
- The comment on guest-shared SWQs explains why `enqcmds_retries` exists; this file is policy, not just mechanics.
- Read together with `irq_process_pending_llist()` in `irq.c`.

## `sources/bpf-next/drivers/dma/idxd/sysfs.c`
Purpose: exports IDXD device, group, engine, and work-queue configuration/state through sysfs and registers the corresponding config devices.

Important symbols/configuration:
- Device types with release hooks: `idxd_engine_device_type`, `idxd_group_device_type`, `idxd_wq_device_type`, `dsa_device_type`, `iax_device_type`.
- Many show/store attributes for engines (`group_id`), groups (read buffer/token settings, traffic classes, progress limits), WQs (mode, size, priority, BOF, type, name, ATS/PRS, occupancy, op_config, driver_name), and device-wide state/capabilities.
- Visibility filters: `idxd_group_attr_visible()`, `idxd_wq_attr_visible()`, `idxd_device_attr_visible()` hide unsupported features based on hardware capability bits or device type.
- Registration helpers: `idxd_register_devices()`, `idxd_unregister_devices()`, plus internal engine/group/WQ registration loops.

Dependencies:
- Uses `idxd.h` conversion helpers like `confdev_to_wq/group/engine/idxd`.
- Consumes capability data decoded elsewhere (`idxd->hw.*`, `idxd->data->type`, `idxd->flags`, `idxd->state`).
- Uses `registers.h` for occupancy MMIO access and version/type constants.

Integration role:
- Main user/admin control surface for configuring queues/groups before enabling the device.
- Also defines teardown ownership for allocated config-device objects.

Risks:
- Many store paths mutate in-memory config only; hardware programming happens elsewhere, so userspace must understand enabled/disabled state gating.
- Several deprecated token attributes alias newer read-buffer naming; compatibility is maintained but adds duplicated paths.
- Cleanup code in registration failure paths is delicate; review loop indices carefully if modifying.
- String setters use `sprintf` into fixed buffers after length checks and trimming; safe as written but easy to regress.

Study notes:
- A lot of policy lives here: what can change only when disabled, what is unsupported on IAX, and what visibility depends on hardware generation.
- The config device hierarchy is as important as the individual attributes.

## `sources/bpf-next/drivers/dma/img-mdc-dma.c`
Purpose: dmaengine driver for the IMG multi-threaded DMA controller, supporting memcpy, slave SG, and cyclic list-based transfers.

Important symbols/configuration:
- Hardware register/bit definitions for per-channel and global MDC blocks.
- Descriptor types: `mdc_hw_list_desc` models hardware list nodes; `mdc_tx_desc` wraps a linked list plus transfer metadata; `mdc_chan` and `mdc_dma` hold per-channel/global state.
- Prep entry points: `mdc_prep_dma_memcpy()`, `mdc_prep_dma_cyclic()`, `mdc_prep_slave_sg()`.
- `mdc_list_desc_config()` computes descriptor fields, burst sizes, and width encodings.
- Runtime/IRQ flow: `mdc_issue_desc()`, `mdc_chan_irq()`, `mdc_get_new_events()`, `mdc_tx_status()`, `mdc_terminate_all()`.

Dependencies:
- Uses `virt-dma` helpers for queueing/completion and a DMA pool for hardware list nodes.
- Integrates with OF DMA via `mdc_of_xlate()`, runtime PM, clocks, syscon/regmap for SoC-specific channel routing.
- SoC hooks in `mdc_dma_soc_data` currently support Pistachio routing.

Integration role:
- Converts dmaengine API requests into hardware-linked list execution and IRQ-driven progression.
- The OF translator ties DMA specifier args to channel/peripheral/thread selection.

Risks:
- `mdc_prep_dma_cyclic()` uses `if (!buf_len && !period_len)`; that rejects only both-zero, so zero `period_len` with nonzero `buf_len` would reach `DIV_ROUND_UP(period_len, ...)` and is unsafe.
- Residue calculation in `mdc_tx_status()` is subtle and depends on command-loaded vs completed bookkeeping.
- Non-cyclic completion starts the next descriptor inside IRQ handling; ordering bugs would affect queue draining.

Study notes:
- Hardware uses one interrupt for “list loaded” before real completions; `cmd_loaded` exists solely to model that.
- List descriptors are chained in CPU memory, but `node_addr` is the hardware-visible next pointer.

## `sources/bpf-next/drivers/dma/imx-dma.c`
Purpose: dmaengine driver for legacy Freescale i.MX1/21/27 DMA hardware, with support for memcpy, slave SG, cyclic, and interleaved/2D transfers.

Important symbols/configuration:
- Register map/macros for the IMX DMA block and channel control bits (`DMA_*`, `CCR_*`, `DCR_*`).
- `imxdma_desc` tracks queued operations and transfer type; `imxdma_channel` manages software queues and channel state; `imxdma_engine` is the controller.
- Transfer prep functions: `imxdma_prep_slave_sg()`, `imxdma_prep_dma_cyclic()`, `imxdma_prep_dma_memcpy()`, `imxdma_prep_dma_interleaved()`.
- Execution/completion pipeline: `imxdma_xfer_desc()`, `imxdma_issue_pending()`, `dma_irq_handler()`, `dma_irq_handle_channel()`, `imxdma_tasklet()`.
- Error/watchdog support: `imxdma_err_handler()`, `imxdma_watchdog()`.

Dependencies:
- Uses classic dmaengine, not `virt-dma`; it manages `ld_free`, `ld_queue`, `ld_active` lists manually.
- OF integration via `imxdma_xlate()`, `of_dma_controller_register()`.
- Requires `struct imx_dma_data` from `<linux/dma/imx-dma.h>` for request line / peripheral setup.

Integration role:
- Adapts older fixed-function DMA hardware into modern dmaengine semantics, including SG emulation and 2D slot sharing.
- Platform probe wires per-channel IRQs differently for IMX1 vs IMX27-family hardware.

Risks:
- Descriptor pool is fixed (`IMXDMA_MAX_CHAN_DESCRIPTORS`); resource exhaustion yields `NULL` preps rather than backpressure.
- Cyclic transfers are implemented with chained SG structures pointing back to themselves; teardown/callback timing must remain exact.
- 2D slot management is global and reference-counted; bugs here would cross-impact channels.
- Error handling is split between IRQ and tasklet paths, making state recovery nontrivial.

Study notes:
- `imxdma_hw_chain()` is the key capability split between IMX27 and older hardware.
- This driver predates widespread `virt-dma` adoption, so queue/state code is more manual than newer DMA drivers.

## `sources/bpf-next/drivers/dma/imx-sdma.c`
Purpose: dmaengine driver for Freescale/NXP Smart DMA (SDMA), including firmware/script loading, channel context programming, slave/ memcpy/cyclic transfer setup, and interrupt-driven virt-dma operation.

Important symbols/configuration:
- Extensive SDMA register definitions and on-device data structures: `sdma_buffer_descriptor`, `sdma_channel_control`, `sdma_context_data`, `sdma_script_start_addrs`, `sdma_firmware_header`.
- Driver state: `sdma_engine`, `sdma_channel`, `sdma_desc`, plus SoC-specific `sdma_driver_data`.
- Script selection/loading: `sdma_get_pc()`, `sdma_load_context()`, `sdma_load_script()`, `sdma_add_scripts()`, `sdma_load_firmware()`.
- Transfer prep and execution: `sdma_prep_memcpy()`, `sdma_prep_slave_sg()`, `sdma_prep_dma_cyclic()`, `sdma_start_desc()`, `sdma_issue_pending()`.
- Channel/event management: `sdma_config_ownership()`, `sdma_event_enable()/disable()`, `sdma_config_channel()`, `sdma_set_watermarklevel_for_p2p()/for_sais()`.

Dependencies:
- Built on `virt-dma`.
- Depends on DT match data for built-in script address tables, optional external firmware, optional IRAM pool, and GPR event-remap programming.
- Uses clk management, firmware loader, regmap/syscon, OF DMA controller registration.

Integration role:
- This is both a DMA driver and a script-runtime manager: transfer behavior depends on which SDMA script PC is programmed into channel context.
- It exposes a generic dmaengine interface while encoding substantial SoC/peripheral-specific policy.

Risks:
- Firmware/script address handling is central; missing external firmware leaves RAM-script users unavailable.
- `sdma_remove()` calls `sdma_free_chan_resources()` for every channel; that assumes clocks/resources can be disabled safely during teardown.
- `sdma_terminate_all()` frees current descriptors asynchronously via work after a delay, so lifetime assumptions are subtle.
- There is a likely typo in probe: `dmaenginem_async_device_register()` looks inconsistent with normal `dma_async_device_register()` naming.

Study notes:
- The most important concept is that SDMA behavior is script-driven; `peripheral_type` selects PCs, watermark interpretation, and event ownership.
- Different SoCs mainly differ in event count, script address tables, and a few quirks like `ecspi_fixed` and `check_ratio`.

## `sources/bpf-next/drivers/dma/ioat/Makefile`
Purpose: build glue for the Intel IOAT DMA driver objects.

Important symbols/configuration:
- `obj-$(CONFIG_INTEL_IOATDMA) += ioatdma.o`
- `ioatdma-y := init.o dma.o prep.o dca.o sysfs.o`

Dependencies:
- Controlled by `CONFIG_INTEL_IOATDMA`.

Integration role:
- Declares that `dca.o` is part of the composite `ioatdma` module/object.

Risks:
- None in logic; only build composition.

Study notes:
- Useful for locating neighboring implementation units not shown here.

## `sources/bpf-next/drivers/dma/ioat/dca.c`
Purpose: DCA provider support for Intel IOAT DMA, including BIOS capability checks, requester slot management, and APIC-ID-to-DCA-tag mapping.

Important symbols/configuration:
- BIOS/CPU gating: `system_has_dca_enabled()`, `dca_enabled_in_bios()`.
- Provider-private state: `struct ioat_dca_priv` with MMIO bases, requester slots, and `tag_map`.
- DCA ops implementation: `ioat_dca_add_requester()`, `ioat_dca_remove_requester()`, `ioat_dca_get_tag()`, `ioat_dca_dev_managed()`.
- Initialization: `ioat_dca_init()` discovers DCA register block, counts requester slots, enables prefetch/MEMWR controls, validates tag map, and registers a `dca_provider`.

Dependencies:
- Linux DCA framework (`struct dca_provider`, `register_dca_provider()`).
- IOAT MMIO register definitions from local `registers.h` and device types from `dma.h`.
- x86 CPUID/APIC helpers, including a non-SMP fallback.

Integration role:
- Lets other PCIe requesters register with the IOAT DCA engine so DMA traffic can use CPU-cache-aware tags.

Risks:
- DCA is heavily platform/firmware dependent; incorrect BIOS tag programming causes hard disable with taint.
- Requester slot management assumes a fixed global requester table format and limited requester count (`slots` from hardware).
- `ioat_dca_get_tag()` ignores `dev`; tags are CPU-derived only once the requester is admitted.

Study notes:
- The key hardware abstraction is the 8-byte `tag_map`, not the requester bookkeeping.
- Initialization is conservative: no DCA unless CPU feature, BIOS enablement, DCA block presence, slot table, and valid tag map all line up.
