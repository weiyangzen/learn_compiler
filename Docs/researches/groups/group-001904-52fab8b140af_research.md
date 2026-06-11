## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc-etr.c`
- Purpose: CoreSight TMC-ETR sink implementation. It allocates trace buffers in several backends (`flat`, in-hardware SG, CATU-backed, reserved memory), programs ETR hardware, exposes sysfs/perf sink ops, and handles crash/panic retention for reserved buffers.
- Important symbols: `struct etr_perf_buffer`, `struct etr_flat_buf`, `struct etr_sg_table`; SG table encoding macros (`ETR_SG_*`); buffer op tables (`etr_flat_buf_ops`, `etr_sg_buf_ops`, `etr_resrv_buf_ops`); mode selection in `tmc_alloc_etr_buf()`; exported helpers like `tmc_alloc_sg_table()`, `tmc_etr_get_buffer()`, `tmc_etr_set_catu_ops()`.
- Dependencies/integration: builds on `tmc_drvdata` and register helpers from `coresight-tmc.h`, CoreSight framework sink callbacks, perf AUX plumbing (`etm_perf_sink_config()`), DMA/IOMMU APIs, optional CATU discovery via `coresight_find_output_type()`, and crash metadata helpers.
- Risks/study notes: this file is concurrency-heavy (`spinlock`, `idr_mutex`, refcounts) and has many mode-specific fallbacks; read buffer ownership rules matter. SG address-to-offset translation and wrap handling are central to correctness. `tmc_panic_sync_etr()` exits via `CS_UNLOCK()` at the `out:` label after already unlocking, which is worth checking closely.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tmc.h`
- Purpose: shared register definitions, capability bits, data structures, and inline helpers for TMC ETB/ETF/ETR drivers.
- Important symbols: TMC register offsets (`TMC_RSZ`, `TMC_STS`, `TMC_AXICTL`, `TMC_FFCR`), capability bits (`TMC_ETR_SG`, `TMC_ETR_AXI_ARCACHE`, `TMC_ETR_SAVE_RESTORE`), `struct tmc_drvdata`, `struct etr_buf`, `struct tmc_sg_table`, `struct tmc_crash_metadata`, `TMC_REG_PAIR()` accessors for `rrp/rwp/dba`.
- Dependencies/integration: consumed by ETR/ETF/ETB implementations; depends on CoreSight access helpers (`csdev_access_relaxed_*`), DMA, IDR, refcounting, and CRC helpers for crash metadata.
- Risks/study notes: this header is the ABI-like contract across TMC source files, especially the layout of `tmc_drvdata` and `etr_buf_operations`. Crash metadata CRC calculation intentionally includes data starting at `crc32_tdata`, so field order matters.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tnoc.c`
- Purpose: Qualcomm Trace NOC / iTNoC link driver that packetizes/forwards ATB traffic and, where supported, assigns a system trace ID.
- Important symbols: `struct trace_noc_drvdata`, register bits for `TRACE_NOC_CTRL`, `TRACE_NOC_XLD`, `TRACE_NOC_SYNCR`; link ops `trace_noc_enable()/disable()` and trace-id callback `trace_noc_id()`.
- Dependencies/integration: registers as CoreSight `CORESIGHT_DEV_TYPE_LINK` with subtype `LINK_MERG`; uses `coresight_trace_id_get_system_id()` for AMBA devices, runtime PM for platform variant, and common clock helpers from `coresight-priv.h`.
- Risks/study notes: AMBA and platform variants share `_tnoc_probe()`, but only AMBA gets a real ATID; platform devices expose no `traceid` sysfs file. Hardware enable path is small and assumes simple refcount semantics, so ordering with runtime PM and clock state is worth reviewing.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpda.c`
- Purpose: Qualcomm TPDA (Trace, Profiling & Diagnostic Aggregator) link/merger driver. It discovers connected TPDM dataset element sizes, configures per-port packetization, and exposes runtime knobs via sysfs.
- Important symbols: `tpda_get_element_size()` recursive topology walk, `tpda_enable_pre_port()`, `tpda_enable_port()`, per-port refcounting via `in->dest_refcnt`, sysfs attributes for trigger/frequency/sync/flush control.
- Dependencies/integration: depends on CoreSight connection graph (`pdata->in_conns`), TPDM type detection from `coresight-tpdm.h`, shared trace-ID allocator, and register definitions in `coresight-tpda.h`.
- Risks/study notes: correctness depends on the topology walk finding at most one TPDM element-size source per port; multiple TPDMs return `-EEXIST`. Many sysfs writes only cache state in `drvdata` and do not touch hardware until the next enable.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpda.h`
- Purpose: TPDA register map, bitfields, driver-private structure, and macros for generating sysfs attributes.
- Important symbols: `TPDA_CR`, `TPDA_Pn_CR(n)`, `TPDA_SYNCR`, `TPDA_FLUSH_CR`; control bits like `TPDA_CR_ATID`, `TPDA_CR_FREQTS`, `TPDA_Pn_CR_CMBSIZE`, `TPDA_Pn_CR_DSBSIZE`; `struct tpda_drvdata`; `tpda_trig_sysfs_rw()` macro.
- Dependencies/integration: used directly by `coresight-tpda.c`; assumes CoreSight device model and Linux sysfs attribute conventions.
- Risks/study notes: `tpda_trig_sysfs_rw()` synthesizes static attribute objects via compound literals, a common kernel pattern but easy to misread. `TPDA_MAX_INPORTS` is defined here but not enforced in the visible code.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpdm.c`
- Purpose: Qualcomm TPDM source driver for programmable datasets (DSB, CMB, MCMB), with extensive sysfs configuration and optional integration-test support.
- Important symbols: dataset capability detection from `CORESIGHT_PERIPHIDR0`; dataset reset/config helpers (`tpdm_reset_datasets()`, `tpdm_enable_dsb()`, `tpdm_enable_cmb()`); source ops `tpdm_enable()/disable()`; large sysfs surface for edge detection, patterns, masks, MSRs, trace modes, timestamps, and MCMB lane selection.
- Dependencies/integration: CoreSight source registration; uses dataset/register definitions from `coresight-tpdm.h`; supports both dynamic AMBA TPDMs with MMIO and “static TPDM” platform devices configured only from firmware properties.
- Risks/study notes: most sysfs state is shadowed in memory then pushed on enable, so stale cached configuration matters. Visibility functions gate which attributes appear based on discovered dataset support and runtime MSR counts; that is the key to understanding the huge attribute tables.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpdm.h`
- Purpose: TPDM register definitions, dataset structures, sysfs attribute-generation macros, and helper predicates for TPDM/static-TPDM detection.
- Important symbols: CMB/DSB register blocks and control bits, dataset feature bits (`TPDM_PIDR0_DS_*`), edge-control packing macros (`EDCR_*`, `EDCMR_*`), `struct dsb_dataset`, `struct cmb_dataset`, `struct tpdm_drvdata`, and `coresight_device_is_tpdm()`.
- Dependencies/integration: consumed by both TPDM and TPDA drivers; relies on CoreSight subtype tagging to identify TPDM devices in graph walks.
- Risks/study notes: the dataset attribute macros drive most of the sysfs ABI. `coresight_is_static_tpdm()` is defined purely as “TPDM source with no MMIO base”, which is important for understanding the dual probe paths.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-tpiu.c`
- Purpose: CoreSight TPIU sink driver for trace-port output, with AMBA and platform/ACPI probe paths and runtime PM support.
- Important symbols: `struct tpiu_drvdata`, sink ops `tpiu_enable()/disable()`, low-level flush/stop sequence in `tpiu_disable_hw()`, probe helper `__tpiu_probe()`.
- Dependencies/integration: registers as `CORESIGHT_DEV_SUBTYPE_SINK_PORT`; depends on CoreSight clock helpers, platform-data parsing, and runtime PM for clock gating.
- Risks/study notes: `tpiu_enable_hw()` is explicitly `TODO`, so enable currently does no real programming beyond refcounting. This file is more of a framework shell plus disable/reset behavior than a complete hardware driver in the visible code.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trace-id.c`
- Purpose: shared dynamic trace-ID allocator for CoreSight CPUs and system sources, including perf-session lifetime handling.
- Important symbols: default `coresight_trace_id_map`, `coresight_trace_id_alloc_new_id()`, per-CPU ID read/get/put helpers, system ID get/put helpers, `coresight_trace_id_perf_start()/perf_stop()`, and odd-ID preference for system components.
- Dependencies/integration: used by multiple CoreSight drivers (`tnoc`, `tpda`, likely ETM/STM elsewhere); relies on `struct coresight_trace_id_map` from the public CoreSight API and Linux bitmap/spinlock/per-CPU primitives.
- Risks/study notes: IDs are intentionally not freed during active perf sessions; the last perf stop releases the whole map. Legacy CPU-ID preference is preserved for compatibility, while system components prefer odd IDs to avoid those legacy slots.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trace-id.h`
- Purpose: public API contract and policy comments for the CoreSight trace-ID allocator.
- Important symbols: reserved-range rules (`CORESIGHT_TRACE_ID_RES_0`, `CORESIGHT_TRACE_ID_RES_TOP`, `IS_VALID_CS_TRACE_ID()`), CPU/system allocation APIs, and perf session notifier APIs.
- Dependencies/integration: included by drivers that allocate trace IDs or manage custom `coresight_trace_id_map` instances.
- Risks/study notes: the header explains the intended allocator semantics better than the call sites do, especially the “IDs stay stable for the duration of all concurrent perf sessions” rule.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trbe.c`
- Purpose: Arm TRBE per-CPU sink driver for perf-based self-hosted trace capture, including AUX ring-buffer management, IRQ-driven wrap handling, CPU hotplug registration, and erratum workarounds.
- Important symbols: `struct trbe_buf`, `struct trbe_cpudata`, `struct trbe_drvdata`; erratum bitmap machinery (`TRBE_WORKAROUND_*`); buffer-limit logic in `compute_trbe_buffer_limit()` and `trbe_normal_offset()`; IRQ path `arm_trbe_irq_handler()`; per-CPU CoreSight sink registration.
- Dependencies/integration: tightly coupled to perf AUX buffers (`perf_output_handle`), self-hosted trace helpers, TRBE sysregs from `coresight-trbe.h`, KVM TRBE trapping helpers, CPU hotplug, and per-CPU IRQ affinity.
- Risks/study notes: this is the most subtle file in the set. Correctness hinges on alignment, wrap/fill semantics, IRQ/update_buffer races, and erratum-specific buffer reshaping. Study the comments around overwrite/write-out-of-range workarounds first; they explain the design.

## `sources/bpf-next/drivers/hwtracing/coresight/coresight-trbe.h`
- Purpose: inline hardware/sysreg helper layer for TRBE, wrapping availability checks, status decoding, and pointer programming.
- Important symbols: `is_trbe_available()`, `is_trbe_enabled()`, `get_trbe_ec()/get_trbe_bsc()`, IRQ/status predicates (`is_trbe_irq`, `is_trbe_wrap`, `is_trbe_abort`), pointer getters/setters for `TRBPTR`, `TRBLIMITR`, `TRBBASER`.
- Dependencies/integration: consumed by `coresight-trbe.c`; depends on arm64 sysreg definitions/macros, perf PMU headers, and CoreSight ETM perf plumbing.
- Risks/study notes: these helpers embed invariants with `WARN_ON()`, so callers rely on them as sanity checks as much as accessor wrappers. Pointer alignment requirements are enforced here.

## `sources/bpf-next/drivers/hwtracing/coresight/ultrasoc-smb.c`
- Purpose: UltraSoC/Siemens SMB sink driver using a hardware circular buffer in system memory, exposed both as a CoreSight sink and as a misc device for direct reads.
- Important symbols: `smb_update_data_size()`, `smb_update_read_ptr()`, `smb_reset_buffer()`, file ops `smb_open/read/release`, sink ops `smb_enable()/disable()`, perf copy path `smb_sync_perf_buffer()` / `smb_update_buffer()`, ACPI DSM-based inport enable/disable.
- Dependencies/integration: CoreSight sink registration, perf AUX sink config via `cs_buffers`, miscdevice user API, ACPI DSM (`ULTRASOC_SMB_DSM_UUID`) to toggle upstream hardware path, and register definitions in `ultrasoc-smb.h`.
- Risks/study notes: sysfs/perf/direct-read modes are mutually serialized with `reading`, `refcnt`, and `pid`. Buffer management is simple ring-buffer logic, but note that the hardware write pointer register is read-only, so software advances by programming only the read pointer.

## `sources/bpf-next/drivers/hwtracing/coresight/ultrasoc-smb.h`
- Purpose: UltraSoC SMB register definitions, default configuration values, buffer structures, and driver-private state.
- Important symbols: SMB global/logical-buffer register offsets, default config macros (`SMB_GLB_CFG_DEFAULT`, `SMB_LB_CFG_LO_DEFAULT`, `SMB_GLB_INT_CFG`, `SMB_LB_INT_CTRL_CFG`), `struct smb_data_buffer`, `struct smb_drv_data`.
- Dependencies/integration: used solely by `ultrasoc-smb.c`; depends on generic kernel bitfield helpers and miscdevice/spinlock types.
- Risks/study notes: the default macros effectively encode the driver’s hardware policy; there is no alternative configuration path in the visible code. `buf_hw_base` is treated as 32-bit physical state.

## `sources/bpf-next/drivers/hwtracing/intel_th/Kconfig`
- Purpose: Kconfig menu for Intel Trace Hub core and subdevices.
- Important symbols/configuration: top-level `INTEL_TH`; transport/probe glue options `INTEL_TH_PCI` and `INTEL_TH_ACPI`; subdevice options `INTEL_TH_GTH`, `INTEL_TH_STH`, `INTEL_TH_MSU`, `INTEL_TH_PTI`; debug option `INTEL_TH_DEBUG`.
- Dependencies/integration: establishes build-time feature matrix and required dependencies (`PCI`, `ACPI`, `STM`, `MMU`, `DEBUG_FS`), with `if INTEL_TH` gating the submenu.
- Risks/study notes: `INTEL_TH_MSU` selects both the storage-unit driver and an additional sink module in the Makefile; the help text makes clear that ACPI mode is host-debugger oriented with limited local controls.

## `sources/bpf-next/drivers/hwtracing/intel_th/Makefile`
- Purpose: build composition for Intel Trace Hub modules.
- Important symbols/configuration: `intel_th.o` from `core.o` plus optional `debug.o`; separate objects for PCI, ACPI, GTH, STH, MSU, PTI; extra `intel_th_msu_sink.o` also tied to `CONFIG_INTEL_TH_MSU`.
- Dependencies/integration: maps the Kconfig symbols to concrete module/object names and shows that MSU support is split into two loadable pieces.
- Risks/study notes: this file is useful for quickly identifying source boundaries and optional debug code, but it encodes no runtime behavior itself.

## `sources/bpf-next/drivers/hwtracing/intel_th/acpi.c`
- Purpose: ACPI glue driver for Intel Trace Hub platform devices.
- Important symbols: static ACPI-specific `intel_th_drvdata` instances with `host_mode_only = 1`; ACPI match table for `INTC1000` and `INTC1001`; `intel_th_acpi_probe()` collecting MEM/IRQ resources and calling `intel_th_alloc()`.
- Dependencies/integration: depends on `intel_th.h` core allocation/free APIs and ACPI companion/device-ID matching; registers as a plain `platform_driver`.
- Risks/study notes: resource collection filters only IRQ/MEM resources into a bounded `resource[TH_MMIO_END]` array, so probe behavior depends on the core’s expected ordering and count. The driver is thin: all substantial behavior is delegated to `intel_th_alloc()` / `intel_th_free()`.
