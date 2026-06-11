## `sources/bpf-next/arch/powerpc/platforms/ps3/repository.c`
- Purpose: LV1 repository access layer for PS3 platform discovery and boot/runtime metadata. `read_node()` is the core primitive; most exported helpers encode repository node names with `make_first_field()`/`make_field()` and decode `v1`/`v2` into bus, device, interrupt, register, storage, memory, SPU, boot-data, BE, and LPM queries.
- Important symbols/config: `PS3_LPAR_ID_CURRENT` vs `PS3_LPAR_ID_PME` selects current partition vs platform-management partition; optional write support is behind `CONFIG_PS3_REPOSITORY_WRITE`; verbose dumps are behind `DEBUG`. `ps3_repository_find_*()` routines provide higher-level enumeration/search, often with hard-coded scan limits of 10 buses/devices/resources.
- Dependencies/integration: wraps LV1 calls such as `lv1_read_repository_node`, `lv1_get_logical_partition_id`, `lv1_create/write/delete_repository_node`; feeds other PS3 subsystems with bus/device topology, SPU resource ids, memory sizing, boot data, and timebase frequency inputs.
- Risks/study notes: many wrappers assign output values even when `read_node()` failed because locals default to 0; callers must honor return codes. Several search loops assume max 10 entries, so limits are ABI/policy-sensitive. `make_first_field()` packs ASCII into a `u64` and mixes in indices/vendor bits, so endianness/layout is worth checking against LV1 conventions.

## `sources/bpf-next/arch/powerpc/platforms/ps3/setup.c`
- Purpose: PS3 machine setup and machine descriptor wiring. Initializes firmware version state, preallocated platform buffers, power control hooks, MMU bootstrap helpers, sysfs exposure, and `ppc_md` callbacks.
- Important symbols/config: exported `ps3_gpu_mutex`; `ps3_get_firmware_version()` and `ps3_compare_firmware_version()` expose parsed version data from `lv1_get_version_info()`. Early parameters `ps3fb=` and `ps3flash=` resize/disable preallocations when `CONFIG_FB_PS3*` or `CONFIG_PS3_FLASH*` are enabled.
- Dependencies/integration: installs platform ops via `define_machine(ps3)`; calls into `ps3_spu_set_platform()`, `smp_init_ps3()`, `ps3_os_area_*()`, `ps3_mm_*()`, and shutdown/sys-manager hooks. `ps3_setup_sysfs()` publishes `/sys/firmware/ps3/fw-version`.
- Risks/study notes: DABR setup filters bits down to what LV1 accepts. Panic path spins forever in `lv1_pause(1)` after stopping CPUs. Preallocation uses `memblock_alloc_or_panic()`, so configuration errors fail hard during early boot.

## `sources/bpf-next/arch/powerpc/platforms/ps3/smp.c`
- Purpose: PS3 SMP/IPI glue that maps generic PPC SMP messages onto PS3 event receive ports.
- Important symbols/config: per-CPU `ps3_ipi_virqs[4]` indexed by `PPC_MSG_*`; `BUILD_BUG_ON()` enforces numeric identity between generic message enums and local array layout. `ps3_smp_ops` supplies `.probe`, `.message_pass`, and `.kick_cpu`.
- Dependencies/integration: uses PS3 event infrastructure (`ps3_event_receive_port_setup/destroy`, `ps3_send_event_locally`, `ps3_register_ipi_irq`, `ps3_register_ipi_debug_brk`) and generic SMP helpers (`smp_request_message_ipi`, `smp_generic_kick_cpu`).
- Risks/study notes: probe loop is hard-coded for CPUs `0..1`, matching PS3’s two PPE threads but making the assumption explicit. Failed port setup/request leaves some `virqs[]` zeroed; later cleanup tolerates that.

## `sources/bpf-next/arch/powerpc/platforms/ps3/spu.c`
- Purpose: PS3 backend for SPU management and privileged register operations. It constructs/enables logical SPEs through LV1, maps their areas, sets up interrupts, and installs `spu_management_ops`/`spu_priv1_ops`.
- Important symbols/config: `struct spu_pdata` caches LV1 resource ids, mapped addresses, and cached priv1 state; `construct_spu()`, `enable_spu()`, `ps3_create_spu()`, and `ps3_destroy_spu()` drive lifecycle. `struct spe_shadow` models the read-only shadow page layout used for fault/status reads.
- Dependencies/integration: consumes SPU resource ids from repository helpers, calls LV1 SPE hypercalls, maps areas with `ioremap*`, sets interrupts via `ps3_spe_irq_setup()`, and plugs into generic SPU core through global `spu_priv1_ops` and `spu_management_ops`.
- Risks/study notes: `ps3_create_spu()` busy-waits until shadow `spe_execution_status` becomes `SPE_EX_STATE_EXECUTED` with no timeout. Several priv1 ops are stubs/no-ops because PS3 LV1 does not expose equivalent functionality. Cleanup path calls `BUG_ON` on disable/destruct failures, so lifecycle errors are fatal.

## `sources/bpf-next/arch/powerpc/platforms/ps3/system-bus.c`
- Purpose: implements the PS3 system bus, device/driver registration, hypervisor open/close mediation, MMIO region management, and DMA ops for SB/IOC0 devices.
- Important symbols/config: global fake parent `ps3_system_bus`; `usage_hack` reference-counts special shared HV opens for USB and GPU; `ps3_open_hv_device()`/`ps3_close_hv_device()` dispatch by `match_id`. `ps3_mmio_region_init()` chooses SB vs IOC0 MMIO ops; per-device DMA ops differ between SB and IOC0.
- Dependencies/integration: integrates with Linux driver core via `bus_type`, uevent/modalias, `device_register()`, `driver_register()`. Uses LV1 device/GPU open/close and MMIO mapping calls plus PS3 DMA mapping helpers.
- Risks/study notes: unsupported or unknown `match_id` paths intentionally `BUG()`. Some DMA paths are incomplete or disabled (`CONFIG_PS3_DYNAMIC_DMA`, IOC0 SG mapping). `ps3_alloc_coherent()` sets local `dma_handle = NULL` on failure instead of `*dma_handle = 0`, so callers rely on the returned pointer, not the handle.

## `sources/bpf-next/arch/powerpc/platforms/ps3/time.c`
- Purpose: PS3 timebase and RTC setup. `ps3_calibrate_decr()` derives `ppc_tb_freq` from repository data; `ps3_get_boot_time()` combines LV1 RTC with OS-area delta; init registers an `rtc-ps3` platform device.
- Important symbols/config: `ppc_proc_freq` is set as `ppc_tb_freq * 40`, encoding PS3-specific processor/timebase ratio.
- Dependencies/integration: depends on `ps3_repository_read_be_tb_freq()`, `lv1_get_rtc()`, `ps3_os_area_get_rtc_diff()`, and `firmware_has_feature(FW_FEATURE_PS3_LV1)`.
- Risks/study notes: failures in timebase/RTC reads are fatal via `BUG_ON`. Only BE index 0 is queried for TB frequency.

## `sources/bpf-next/arch/powerpc/platforms/pseries/Kconfig`
- Purpose: configuration surface for pSeries platform support and major subfeatures: SPLPAR, DTL, energy, IO event IRQs, LPARCFG, shared-memory LPAR, CMM, HTM dump, hypervisor PMUs, IBMVIO/IBMEBUS, PKS, PAPR SCM, and secure VM.
- Important symbols/config: `PPC_PSERIES` selects a large base feature set including RTAS, XICS/XIVE, SMP, SWIOTLB, and PCI/MSI infrastructure. Many follow-on options default `y` or `m`, so pSeries builds pull in substantial platform code by default.
- Dependencies/integration: controls compilation of files in `platforms/pseries/Makefile`; flags like `PPC_PSERIES_DEBUG`, `CMM`, `HTMDUMP`, `IO_EVENT_IRQ`, and `PPC_SVM` directly gate code paths seen in this subset.
- Risks/study notes: several symbols are internal/no-prompt plumbing (`PARAVIRT*`, `IBMVIO`, `PSERIES_PLPKS`). Help text indicates runtime behavior assumptions, especially SPLPAR/shared-memory LPAR and SVM.

## `sources/bpf-next/arch/powerpc/platforms/pseries/Makefile`
- Purpose: build manifest for pSeries objects and config-conditioned compilation.
- Important symbols/config: `ccflags-$(CONFIG_PPC_PSERIES_DEBUG) += -DDEBUG` globally enables debug logging. Core objects always include hypervisor, RTAS, PCI, hotplug, firmware, and platform setup code; many optional objects are tied to `CONFIG_*` switches.
- Dependencies/integration: maps Kconfig symbols to translation units, including this subset’s `hvCall.o`, `dlpar.o`, `dtl.o`, `cmm.o`, `eeh_pseries.o`, `htmdump.o`, `ibmebus.o`, `io_event_irq.o`, `cc_platform.o`, `hvconsole.o`, `hvcserver.o`.
- Risks/study notes: `KASAN_SANITIZE_ras.o := n` and `KASAN_SANITIZE_kexec.o := n` document real-mode safety constraints.

## `sources/bpf-next/arch/powerpc/platforms/pseries/cc_platform.c`
- Purpose: pSeries implementation of generic confidential-computing attribute query.
- Important symbols/config: `cc_platform_has()` currently recognizes only `CC_ATTR_MEM_ENCRYPT` and proxies it to `is_secure_guest()`.
- Dependencies/integration: exported through `EXPORT_SYMBOL_GPL`, allowing generic CC code to ask platform capability questions; built only when `CONFIG_ARCH_HAS_CC_PLATFORM` is enabled via the Makefile/Kconfig path.
- Risks/study notes: intentionally narrow surface; all non-memory-encryption attributes return false.

## `sources/bpf-next/arch/powerpc/platforms/pseries/cmm.c`
- Purpose: Collaborative Memory Manager balloon driver for PowerVM shared-memory LPARs. Periodically reads hypervisor loan requests, loans/frees pages, exposes sysfs state, and reacts to OOM, reboot, and memory-hotplug events.
- Important symbols/config: module params govern polling, hotplug delay, OOM reclaim size, minimum retained memory, debug, disable, and simulation. Core state is `loaned_pages`, `loaned_pages_target`, `oom_freed_pages`, `b_dev_info`, and `cmm_thread_ptr`.
- Dependencies/integration: uses `h_get_mpp`, `plpar_hcall_norets(H_PAGE_INIT, ...)`, balloon helpers, OOM/reboot/memory notifiers, and a dedicated `cmm` sysfs subsystem. Optional migration hook is enabled with `CONFIG_BALLOON_MIGRATION`.
- Risks/study notes: page-state transitions attempt rollback on partial failures but ignore some restore errors. Thread logic deliberately suspends around hotplug by mutex/flag coordination. Simulation mode bypasses firmware and adds an extra writable sysfs target, useful for study/testing.

## `sources/bpf-next/arch/powerpc/platforms/pseries/dlpar.c`
- Purpose: dynamic logical partitioning coordinator for memory/CPU/pmem/DT hotplug events and a manual sysfs control path.
- Important symbols/config: `dlpar_configure_connector()` decodes RTAS `configure-connector` output into temporary `device_node`/`property` trees using `struct cc_workarea`; `handle_dlpar_errorlog()` dispatches by `resource`. `queue_hotplug_event()` offloads eventlog handling to an ordered workqueue.
- Dependencies/integration: relies on RTAS work areas/tokens, OF changesets/attach/detach helpers, and subsystem-specific handlers `dlpar_memory()`, `dlpar_cpu()`, `dlpar_hp_pmem()`. `machine_device_initcall(pseries, dlpar_sysfs_init)` exposes a `kernel_kobj` sysfs entry for manual requests.
- Risks/study notes: configure-connector parsing is state-machine-driven and sensitive to firmware return codes like `NEXT_CHILD`, `NEXT_PROPERTY`, `PREV_PARENT`. Temporary DT nodes are manually allocated/freed; attachment failures must preserve ownership discipline. User command parsing accepts only `memory`, `cpu`, and `dt` in this visible code.

## `sources/bpf-next/arch/powerpc/platforms/pseries/dtl.c`
- Purpose: dispatch trace log support for SPLPAR, with two roles: optional debugfs exposure of per-CPU DTL buffers and stolen-time accounting for virtual CPU accounting.
- Important symbols/config: under `CONFIG_DTL`, `struct dtl` manages per-CPU buffers/read positions; `dtl_enable()`/`dtl_disable()` arbitrate exclusive readers. Under `CONFIG_VIRT_CPU_ACCOUNTING_NATIVE`, a secondary per-CPU ring/consumer path mirrors entries for debugfs while accounting code owns the underlying hardware log.
- Dependencies/integration: touches `lppaca` DTL fields, hypervisor DTL registration, debugfs, and local PACA accounting. `pseries_accumulate_stolen_time()` and `pseries_calculate_stolen_time()` are the runtime consumers outside debugfs.
- Risks/study notes: ring-buffer overflow is explicitly handled by skipping ahead when firmware index outruns the software reader. File reads require byte counts aligned to `sizeof(struct dtl_entry)`. Access is serialized by `dtl_access_lock` from the broader DTL subsystem, not defined here.

## `sources/bpf-next/arch/powerpc/platforms/pseries/eeh_pseries.c`
- Purpose: pSeries platform implementation of EEH (Enhanced Error Handling) over RTAS, including PE discovery, state query, reset, log retrieval, bridge reconfiguration, and limited error injection.
- Important symbols/config: RTAS tokens are resolved in `eeh_pseries_init()`. `pseries_eeh_init_edev()` is central: it computes `pe_config_addr`, enables EEH on a temporary PE, classifies bridge/root/downstream capabilities, and inserts the device into the EEH PE tree.
- Dependencies/integration: integrates with generic EEH core via `struct eeh_ops`, with PCI DT state via `pci_dn`/`eeh_dev`, and with RTAS helpers for config-space access and PE operations. `ppc_md.pcibios_bus_add_device` is overridden so new PCI devices get EEH setup automatically.
- Risks/study notes: fallback handling exists for old/new RTAS calls (`get-config-addr-info`, `read-slot-reset-state`). Some paths are virtualization-aware (`CONFIG_PCI_IOV`, VF allow-unfreeze). Several failures degrade to “unsupported on device” rather than panicking, but initialization during kdump/reset may issue broad PHB resets.

## `sources/bpf-next/arch/powerpc/platforms/pseries/event_sources.c`
- Purpose: tiny helper to request up to 16 interrupts from an OF `event-sources` node.
- Important symbols/config: `request_event_sources_irqs()` loops `of_irq_get(np, i)` and `request_irq()` until no more IRQs are found.
- Dependencies/integration: used by event-source clients such as `io_event_irq.c`.
- Risks/study notes: returns early on the first missing IRQ or request failure, so partially registered prefixes are possible and cleanup is delegated to callers/platform lifecycle.

## `sources/bpf-next/arch/powerpc/platforms/pseries/firmware.c`
- Purpose: early firmware feature detection for pSeries from flat DT properties before the device tree is unflattened.
- Important symbols/config: `hypertas_fw_features_table[]` maps `ibm,hypertas-functions` strings to `FW_FEATURE_*` bits, including wildcard suffix handling; `vec5_fw_features_table[]` maps architecture vector 5 bits to firmware feature bits.
- Dependencies/integration: `pseries_probe_fw_features()` runs `of_scan_flat_dt()`, setting global `powerpc_firmware_features` used widely across the platform. Secure-guest mode disables `FW_FEATURE_PUT_TCE_IND` even if firmware advertises it.
- Risks/study notes: matching logic is string-table driven and tolerant of missing properties. Only depth-1 flat-DT nodes named `rtas`/`rtas@0` and `chosen` are examined here.

## `sources/bpf-next/arch/powerpc/platforms/pseries/hotplug-cpu.c`
- Purpose: CPU hotplug and DLPAR CPU add/remove support for pSeries, including RTAS stop-self handling, OF reconfig notifications, CPU ID allocation for newly added SMT groups, and manual probe/release hooks.
- Important symbols/config: `find_cpu_id_range()` preserves contiguous sibling CPU IDs; `node_recorded_ids_map[]` tracks IDs previously associated with NUMA nodes. Runtime offlining path is `pseries_cpu_disable()` + `pseries_cpu_offline_self()` + `pseries_cpu_die()`.
- Dependencies/integration: tied to RTAS stop/query tokens, XICS/XIVE teardown, OF reconfig notifiers, DLPAR connector parsing, CPU device online/offline, NUMA updates, and `smp_ops` callbacks installed by `pseries_cpu_hotplug_init()`.
- Risks/study notes: CPU addition/removal coordinates multiple representations: present mask, PACA hard IDs, NUMA lookup, OF tree, and DRC state. Removal explicitly refuses the last online CPU. Several rollback paths reacquire DRC or re-online CPUs to recover partial failures.

## `sources/bpf-next/arch/powerpc/platforms/pseries/hotplug-memory.c`
- Purpose: pSeries memory DLPAR support around DRMEM/LMB metadata, associativity updates, online/offline/remove/add flows, and OF reconfiguration tracking.
- Important symbols/config: `update_lmb_associativity_index()` may extend `/ibm,dynamic-reconfiguration-memory`’s `ibm,associativity-lookup-arrays`; `dlpar_add_lmb()` and `dlpar_remove_lmb()` are the core per-LMB operations. Public dispatcher `dlpar_memory()` supports add/remove by count, index, or indexed-count.
- Dependencies/integration: uses DRMEM iterators/flags, generic memory hotplug (`__add_memory`, `__remove_memory`, `device_online/offline`), memblock bookkeeping, FADUMP checks, and OF reconfig notifiers.
- Risks/study notes: code carefully stages DRC acquisition/release and reservation markers to rollback multi-LMB operations. Remove support is compiled out without `CONFIG_MEMORY_HOTREMOVE`. OF property cloning/updating is manual and sensitive to property layout assumptions.

## `sources/bpf-next/arch/powerpc/platforms/pseries/htmdump.c`
- Purpose: debugfs-driven interface to PHYP Hardware Trace Macro operations and dump streams.
- Important symbols/config: global controls `nodeindex`, `nodalchipindex`, `coreindexonchip`, `htmtype`, `htmconfigure`, `htmstart`, `htmsetup`, `htmflags`; files include `trace`, `htmstatus`, `htminfo`, `htmcaps`, and `htmsystem_mem`. `htm_return_check()` normalizes HCALL return codes into file-operation semantics.
- Dependencies/integration: uses `htm_hcall_wrapper()` hypercalls, `arch_debugfs_dir`, and module init/exit; disabled in KVM guests.
- Risks/study notes: state is global rather than per-open/per-reader, so concurrent debugfs users share buffers and controls. Several read paths interpret structured output headers manually (`offset` at `+0x8`, entry count at `+0x10`), so ABI changes in H_HTM buffers would be fragile.

## `sources/bpf-next/arch/powerpc/platforms/pseries/hvCall.S`
- Purpose: low-level PowerPC assembly stubs for pSeries hypervisor calls, including traced and raw variants, plus 9-argument forms.
- Important symbols/config: exported entry points include `plpar_hcall_norets[_notrace]`, `plpar_hcall`, `plpar_hcall_raw`, `plpar_hcall9`, and `plpar_hcall9_raw`. Under `CONFIG_TRACEPOINTS`, `HCALL_INST_PRECALL`/`POSTCALL` save arguments and invoke `__trace_hcall_entry/exit`; `CONFIG_JUMP_LABEL` controls fast static-branching for trace enablement.
- Dependencies/integration: uses `HVSC` instruction, PACA field `PACASRR_VALID`, stack ABI slots `STK_PARAM()`, and optional tracepoint refcount/static key infrastructure. Raw variants avoid per-CPU instrumentation to remain safe in real mode for kexec/kdump.
- Risks/study notes: call wrappers manually shuffle arguments/return buffers across volatile registers and stack slots; ABI correctness matters. Clearing `PACASRR_VALID` after each call is part of exception recovery state hygiene.

## `sources/bpf-next/arch/powerpc/platforms/pseries/hvCall_inst.c`
- Purpose: hypervisor-call instrumentation consumer for the tracepoints emitted by `hvCall.S`, exposing per-CPU per-opcode counts and timing in debugfs.
- Important symbols/config: `struct hcall_stats` tracks counts, TB time, PURR time, and per-call start snapshots. `probe_hcall_entry()`/`probe_hcall_exit()` update per-CPU arrays indexed by `opcode / 4`.
- Dependencies/integration: registers with `trace_hcall_entry/exit`; only active when firmware advertises `FW_FEATURE_LPAR`. Creates `debugfs/hcall_inst/cpuN` files backed by a seq-file view.
- Risks/study notes: PURR accounting is conditional on `CPU_FTR_PURR`; unsupported CPUs still expose call count/TB totals. No teardown path is shown because this is platform initcall code, not a loadable module.

## `sources/bpf-next/arch/powerpc/platforms/pseries/hvconsole.c`
- Purpose: simple LPAR virtual terminal console I/O wrappers.
- Important symbols/config: `hvc_get_chars()` issues `H_GET_TERM_CHAR` and copies two returned 64-bit payload words into the caller buffer; `hvc_put_chars()` issues `H_PUT_TERM_CHAR` with up to `MAX_VIO_PUT_CHARS`.
- Dependencies/integration: exported for generic HVC/console code; relies on `plpar_hcall()`/`plpar_hcall_norets()` and endian conversions.
- Risks/study notes: caller buffer assumptions are strict: transmit buffer must be at least 16 bytes, and receive path treats it as two `unsigned long` words. Busy on write is surfaced as `-EAGAIN`; read converts non-success to zero bytes rather than a negative errno.

## `sources/bpf-next/arch/powerpc/platforms/pseries/hvcserver.c`
- Purpose: API layer for PPC64 virtual I/O console server management: enumerate partners, register/free partner connections.
- Important symbols/config: `hvcs_convert()` maps HCALL results to errno space; `hvcs_get_partner_info()` iterates `H_VTERM_PARTNER_INFO` results into a caller-owned list of `hvcs_partner_info`; `hvcs_register_connection()` and `hvcs_free_connection()` wrap `H_REGISTER_VTERM`/`H_FREE_VTERM`.
- Dependencies/integration: exported symbols serve higher-level HVCS drivers; requires a page-sized caller-provided scratch buffer for partner iteration.
- Risks/study notes: partner iteration protocol uses `~0UL` sentinels and firmware-written state in `pi_buff`. Allocation is `GFP_ATOMIC`, indicating expected use under tight locking/interrupt constraints.

## `sources/bpf-next/arch/powerpc/platforms/pseries/ibmebus.c`
- Purpose: IBM eBus infrastructure for OF-described GX/eBus adapters, including its own bus type, DMA ops, irq helpers, sysfs probe/remove controls, and OF platform-device instantiation.
- Important symbols/config: built around fake parent `ibmebus_bus_device` and exported `ibmebus_bus_type`. Auto-probes devices matching `IBM,lhca` and `IBM,lhea`; drivers can also trigger device creation for their own OF match tables via `ibmebus_register_driver()`.
- Dependencies/integration: integrates with OF platform devices, Linux bus/driver model, irqdomain mapping, and simple DMA ops that mostly identity-map kernel virtual addresses.
- Risks/study notes: DMA implementation is minimal and assumes direct kernel-accessible memory; `DMA_ATTR_MMIO` is rejected. Manual sysfs `probe`/`remove` operate on OF paths and can dynamically instantiate/unregister devices.

## `sources/bpf-next/arch/powerpc/platforms/pseries/io_event_irq.c`
- Purpose: RTAS IO event interrupt fanout. Retrieves IO-event extended error logs on interrupt and dispatches them through an atomic notifier chain.
- Important symbols/config: exported `pseries_ioei_notifier_list`; `ioei_interrupt()` loops `check-exception` until RTAS stops returning events. `ioei_find_event()` validates RTAS log type and locates the IO event section payload.
- Dependencies/integration: uses `/event-sources/ibm,io-events` OF node, RTAS `check-exception`, platform error-log parsers, and `request_event_sources_irqs()` helper from `event_sources.c`.
- Risks/study notes: one IRQ may represent multiple queued events, so handler intentionally drains in a loop. Events are broadcast to handlers until someone claims them via notifier return semantics; ordering is therefore shared global policy rather than per-scope routing.
