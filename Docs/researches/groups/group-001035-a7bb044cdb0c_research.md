## `sources/bpf-next/drivers/acpi/processor_core.c`
- Purpose: translates ACPI processor identifiers into physical CPU IDs and Linux CPU IDs, primarily by parsing `_MAT` first and MADT second; also exposes IOAPIC lookup helpers when `CONFIG_ACPI_HOTPLUG_IOAPIC` is enabled.
- Important symbols: `get_madt_table()` caches MADT mapping; `map_*()` helpers cover x86 LAPIC/x2APIC/LSAPIC plus ARM GICC MPIDR, RISC-V RINTC hartid, and LoongArch CORE_PIC; exported APIs are `acpi_get_phys_id()`, `acpi_get_cpuid()`, `acpi_map_cpuid()`.
- Dependencies: ACPICA table/object APIs (`acpi_get_table`, `acpi_evaluate_object`, `_MAT`), CPU topology helpers (`cpu_physical_id`, `for_each_possible_cpu`), and MADT entry layouts from `acpi/processor.h`.
- Integration role: this is the identifier bridge used by ACPI processor enumeration and hotplug paths to connect namespace objects to kernel CPU numbers.
- Risks: MADT walking advances by `header->length` without an explicit zero-length guard, so malformed firmware could cause a stuck/unsafe walk; `map_mat_entry()` handles several MADT subtypes but omits `ACPI_MADT_TYPE_RINTC`, so `_MAT`-based RISC-V mappings would fall back to MADT only.
- Study notes: the file distinguishes “device declaration” vs legacy processor object matching rules per architecture; `acpi_map_cpuid()` has explicit UP-kernel fallback semantics for firmware that exposes multiple CPU handles without SMP tables.

## `sources/bpf-next/drivers/acpi/processor_driver.c`
- Purpose: top-level ACPI processor driver lifecycle, including driver registration, CPU hotplug callbacks, ACPI notify handling, cpufreq notifier hookup, and init/exit sequencing.
- Important symbols: `acpi_processor_notify()` handles performance/power/throttling/highest-perf events; `__acpi_processor_start()` wires CPPC, power, performance, thermal, and notify state; `acpi_soft_cpu_online()` / `acpi_soft_cpu_dead()` integrate with CPU hotplug.
- Dependencies: ACPI device core, `cpu_subsys`, cpufreq/cpuidle, thermal support, processor submodules via `internal.h`, and CPPC helpers.
- Integration role: this is the coordinator for the processor submodules; it registers the idle driver early, starts per-CPU ACPI state on online, and tears it down on remove.
- Risks: `cpuhp_setup_state_nocalls(CPUHP_ACPI_CPUDRV_DEAD, ...)` has no error handling in this file; behavior depends heavily on submodule init order, especially `acpi_processor_power_init()` before thermal registration and notify installation.
- Study notes: the driver intentionally remains loadable when ACPI is disabled so non-ACPI cpufreq drivers can still use exported symbols; soft-online logic distinguishes “first physical online” from normal online transitions via `previously_online`.

## `sources/bpf-next/drivers/acpi/processor_idle.c`
- Purpose: ACPI cpuidle backend implementing classic C-states (`_CST`/FADT/PBLK) and hierarchical LPI states (`_LPI`), plus cpuidle driver/device registration and hotplug/state-refresh flows.
- Important symbols/configuration: module params `max_cstate`, `nocst`, `bm_check_disable`, `latency_factor`; `acpi_processor_get_power_info()` prefers LPI then falls back to C-states; `acpi_processor_register_idle_driver()` and `acpi_processor_power_init()` bind ACPI power info into `cpuidle`; weak arch hooks include `acpi_processor_ffh_lpi_probe()` / `acpi_processor_ffh_lpi_enter()`.
- Dependencies: cpuidle core, ACPICA object evaluation, x86 APIC/TSC quirks, DMI-based firmware workarounds, context tracking, and architecture-specific FFH/LPI entry helpers.
- Integration role: provides the ACPI-owned cpuidle driver (`acpi_idle_driver`) used when native idle drivers do not take over; also reinitializes all cpuidle devices on ACPI power-state change notifications.
- Risks: `acpi_cst_latency_sort()` swaps only `latency` fields, not full state records, so a firmware “out of order” workaround can decouple latency from the matching entry method/address/description; many code paths trust firmware-provided state encodings and hierarchy depth with only partial validation.
- Study notes: there are two major models here: legacy `struct acpi_processor_cx` states indexed by ACPI C-state number, and flattened `struct acpi_lpi_state` composites built from processor/container `_LPI` packages; C3 handling is tightly coupled to bus-master arbitration and timer-broadcast rules.

## `sources/bpf-next/drivers/acpi/processor_pdc.c`
- Purpose: builds and evaluates `_PDC` capability buffers for processor objects as part of firmware/OS capability handshake.
- Important symbols: `acpi_set_pdc_bits()` fills the three-word buffer; `acpi_processor_set_pdc()` allocates/evaluates/frees one `_PDC` object list; `acpi_early_processor_set_pdc()` walks processor namespace objects early in boot.
- Dependencies: ACPICA namespace walking, processor presence checks, and arch hooks `arch_has_acpi_pdc()` / `arch_acpi_set_proc_cap_bits()`.
- Integration role: early-boot firmware negotiation path for newer processor features before full processor-driver startup.
- Risks: capability payload is fixed at 12 bytes and entirely arch-driven; failures to evaluate `_PDC` only downgrade behavior and mostly log at debug level.
- Study notes: both `Processor` namespace objects and `ACPI_PROCESSOR_DEVICE_HID` devices are covered, and absent processors are skipped via `processor_physically_present()`.

## `sources/bpf-next/drivers/acpi/processor_perflib.c`
- Purpose: ACPI performance-state support library, combining `_PPC` platform limits with x86 `_PCT`/`_PSS`/`_PSD` parsing and cpufreq QoS integration.
- Important symbols/configuration: module param `ignore_ppc`; `_PPC` flow is centered on `acpi_processor_get_platform_limit()` and `acpi_processor_ppc_has_changed()`; x86 performance parsing uses `acpi_processor_get_performance_control()`, `acpi_processor_get_performance_states()`, and exported `acpi_processor_get_performance_info()`.
- Dependencies: cpufreq policy/QoS APIs, ACPICA method evaluation, x86 MSRs for AMD frequency fixups, and per-CPU `processors` state.
- Integration role: mediates firmware performance constraints into cpufreq, and prepares shared-domain information (`_PSD`) before processor performance drivers fully register.
- Risks: `_PSS` validation compacts valid entries over invalid ones in-place, which preserves availability but can silently reorder/trim firmware data; `acpi_processor_notify_smm()` uses static `is_done` state without visible locking.
- Study notes: the file splits generic `_PPC` handling from `CONFIG_X86`-gated P-state control; `acpi_processor_preregister_performance()` temporarily assigns `pr->performance` just long enough to parse `_PSD` and shared masks, then clears it again.

## `sources/bpf-next/drivers/acpi/processor_thermal.c`
- Purpose: exposes each processor as a thermal cooling device, combining cpufreq reduction steps and ACPI throttling states into one cooling-state space.
- Important symbols/configuration: `cpufreq_thermal_max_step`, `cpufreq_thermal_reduction_pctg`, per-package `cpufreq_thermal_reduction_step`; callbacks are `processor_get_max_state()`, `processor_get_cur_state()`, `processor_set_cur_state()`.
- Dependencies: thermal cooling framework, cpufreq QoS, processor throttling support, topology helpers, and ACPI processor objects.
- Integration role: links ACPI processor thermal policy to generic Linux thermal governors through `thermal_cooling_device_register()`.
- Risks: “per package” state is emulated via `phys_package_first_cpu()` and explicitly loses state across some hot-unplug scenarios; cooling steps depend on cpufreq policy presence and silently degrade when cpufreq is absent.
- Study notes: cooling levels first consume cpufreq reduction states, then spill into ACPI T-states; sysfs links are created in both directions between processor device and cooling device.

## `sources/bpf-next/drivers/acpi/processor_throttling.c`
- Purpose: implements ACPI T-state throttling via `_PTC`/`_TSS`/`_TPC`/`_TSD` when available, with FADT duty-cycle fallback otherwise.
- Important symbols/configuration: module param `ignore_tpc`; `acpi_processor_get_throttling_info()` chooses PTC vs FADT backend and initializes coordination; `__acpi_processor_set_throttling()` applies coordinated changes across shared CPUs.
- Dependencies: ACPICA control/status methods, cpumasks and CPU hotplug state, I/O port or fixed-hardware register access, x86 MSR helpers, and processor limit state.
- Integration role: supplies throttling state for thermal control and ACPI notify paths, including platform-limit reevaluation through `_TPC`.
- Risks: in the coordinated `SW_ALL/HW_ALL` path, the loop calls `call_on_cpu(pr->id, ...)` for every affected CPU instead of `call_on_cpu(i, ...)`, so writes appear to execute on the initiating CPU only; `acpi_get_throttling_value()` accepts `state == state_count`, which can index one past the valid `states_tss` array.
- Study notes: coordination metadata comes from `_TSD`; if parsing fails for any CPU, the code falls back to per-CPU maps and `DOMAIN_COORD_TYPE_SW_ALL`.

## `sources/bpf-next/drivers/acpi/property.c`
- Purpose: parses ACPI `_DSD` properties and subnodes into Linux `fwnode` abstractions, including property lookup, graph/reference resolution, and child-node enumeration.
- Important symbols: GUID tables `prp_guids`, `ads_guid`, `buffer_prop_guid`; lifecycle functions `acpi_init_properties()` / `acpi_free_properties()`; query APIs `acpi_dev_get_property()`, `acpi_node_prop_get()`, `__acpi_node_get_property_reference()`; fwnode ops are emitted by `DECLARE_ACPI_FWNODE_OPS`.
- Dependencies: ACPICA object typing/evaluation, firmware-node core, device graph helpers, and ACPI data-node infrastructure from `internal.h`.
- Integration role: this is the ACPI-side equivalent of Device Tree property plumbing, making `_DSD` data accessible through generic property and graph APIs used by many subsystems.
- Risks: the file intentionally treats several property GUIDs as interchangeable, which simplifies handling but admits combinations firmware specs would consider invalid; embedded package references lose original AML scope, so relative-path subnode references are intentionally rejected there.
- Study notes: buffer properties are special-cased by evaluating named ACPI objects into actual buffer-valued properties; reference properties support both `LocalReference` objects and string pathnames, and can carry integer arguments after each reference.

## `sources/bpf-next/drivers/acpi/reboot.c`
- Purpose: ACPI-based reboot path using the FADT reset register.
- Important symbols: `acpi_reboot()` chooses PCI config vs system memory/I/O reset handling; `acpi_pci_reboot()` performs bus-0 config-space reset writes when `CONFIG_PCI` is enabled.
- Dependencies: FADT global data, optional PCI core, `acpi_reset()`, and `mdelay()`.
- Integration role: fallback/alternate reboot mechanism driven by firmware reset-register metadata.
- Risks: only PCI config, system memory, and system I/O address spaces are handled; unsupported spaces are ignored after the switch. A fixed 15 ms delay is used to avoid racing later reboot mechanisms.
- Study notes: the implementation explicitly ignores FADT bit-width/offset fields because common firmware behavior does too.

## `sources/bpf-next/drivers/acpi/resource.c`
- Purpose: converts ACPI resource descriptors (`_CRS`, `_DMA`) into Linux `struct resource` / `resource_entry` objects and provides IRQ/resource helper APIs.
- Important symbols: `acpi_dev_resource_memory()`, `acpi_dev_resource_io()`, `acpi_dev_resource_address_space()`, `acpi_dev_resource_interrupt()`, `acpi_dev_get_resources()`, `acpi_dev_get_dma_resources()`, `acpi_resource_consumer()`.
- Dependencies: ACPICA resource walkers/converters, Linux resource/IRQ registration, DMI quirk tables, and optional x86 IRQ override behavior.
- Integration role: shared ACPI resource-decoding layer used broadly by bus and device drivers to interpret firmware resource assignments.
- Risks: `acpi_dev_resource_len_valid()` intentionally does not require `reslen == len` because firmware often lies, so malformed-but-nonempty descriptors may still pass; IRQ override behavior is highly platform- and DMI-dependent and can materially change interrupt polarity/trigger mode.
- Study notes: extended IRQ descriptors are treated differently from legacy IRQ descriptors for override purposes; producer/consumer and translation-offset semantics are preserved in address-space windows through `resource_win.offset`.

## `sources/bpf-next/drivers/acpi/riscv/Kconfig`
- Purpose: declares the RISC-V-specific ACPI `CONFIG_ACPI_RIMT` symbol.
- Important configuration: `config ACPI_RIMT` is a bare `bool`, so visibility/selection is expected elsewhere.
- Integration role: gates compilation of the RIMT parser and related IOMMU mapping support.
- Study notes: this file is minimal; the actual build wiring appears in the matching `Makefile`.

## `sources/bpf-next/drivers/acpi/riscv/Makefile`
- Purpose: build manifest for RISC-V ACPI support objects.
- Important configuration: always builds `rhct.o init.o irq.o`; conditionally builds `cpuidle.o` under `CONFIG_ACPI_PROCESSOR_IDLE`, `cppc.o` under `CONFIG_ACPI_CPPC_LIB`, and `rimt.o` under `CONFIG_ACPI_RIMT`.
- Integration role: shows the RISC-V ACPI split between baseline table/IRQ support and optional processor idle/CPPC/IOMMU features.
- Study notes: `cpuidle.o` hooks into generic processor-idle weak symbols, while `cppc.o` hooks into generic CPPC FFH helpers.

## `sources/bpf-next/drivers/acpi/riscv/cppc.c`
- Purpose: implements RISC-V FFH CPPC register access using the SBI CPPC extension or selected CSRs.
- Important symbols: `SBI_EXT_CPPC`, `cpc_read_ffh()`, `cpc_write_ffh()`, `cpc_ffh_supported()`, `sbi_cppc_init()`; FFH decoding uses `FFH_CPPC_TYPE()`, `FFH_CPPC_SBI_REG()`, and `FFH_CPPC_CSR_NUM()`.
- Dependencies: SBI version/extension probing, `smp_call_function_single()`, CSR accessors, and the generic ACPI CPPC FFH API.
- Integration role: arch backend for generic ACPI CPPC code on RISC-V.
- Risks: `cpc_ffh_supported()` always returns true even when the SBI CPPC extension is absent and CSR support is very limited; CSR access only supports `CSR_TIME` reads and rejects all writes.
- Study notes: SBI accesses are executed on the target CPU via IPI, and IRQ-disabled callers are rejected up front.

## `sources/bpf-next/drivers/acpi/riscv/cpuidle.c`
- Purpose: validates and enters RISC-V ACPI FFH LPI states using SBI HSM suspend states.
- Important symbols: `acpi_processor_ffh_lpi_probe()` validates every nonzero LPI entry, and `acpi_processor_ffh_lpi_enter()` dispatches to retention vs non-retention suspend entry macros based on `SBI_HSM_SUSP_NON_RET_BIT`.
- Dependencies: generic ACPI processor idle core, RISC-V cpuidle/suspend support, SBI HSM feature probing, and per-CPU `processors`.
- Integration role: supplies the RISC-V implementation of the weak FFH LPI hooks used by `processor_idle.c`.
- Risks: only FFH/SBI-encoded LPIs are accepted; any malformed address encoding or invalid SBI power-state value rejects the entire CPU’s LPI setup.
- Study notes: validation explicitly checks FFH type bits `[63:60]`, reserved bits `[59:32]`, and interprets the low 32 bits as the SBI suspend state.

## `sources/bpf-next/drivers/acpi/riscv/init.c`
- Purpose: RISC-V ACPI architecture init hook.
- Important symbols: `acpi_arch_init()` initializes GSI mapping unconditionally and RIMT support conditionally with `IS_ENABLED(CONFIG_ACPI_RIMT)`.
- Dependencies: `riscv_acpi_init_gsi_mapping()` and `riscv_acpi_rimt_init()` from the local arch support.
- Integration role: central entry point that wires RISC-V-specific ACPI table/IRQ initialization into generic ACPI startup.
- Study notes: this file is a thin dispatcher; the substantive logic lives in `irq.c` and `rimt.c`.

## `sources/bpf-next/drivers/acpi/riscv/init.h`
- Purpose: local header for RISC-V ACPI init helpers.
- Important symbols: prototypes for `riscv_acpi_init_gsi_mapping()` and `riscv_acpi_rimt_init()`.
- Integration role: shared declaration point for the small RISC-V ACPI init cluster.
- Study notes: no guards or extra structure beyond `linux/init.h` inclusion.

## `sources/bpf-next/drivers/acpi/riscv/irq.c`
- Purpose: manages RISC-V ACPI interrupt-controller discovery, GSI-to-controller mapping, probe ordering, and automatic dependency generation.
- Important symbols: global `ext_intc_list`; `arch_sort_irqchip_probe()` sorts MADT probe entries by subtype so RINTC/IMSIC/APLIC/PLIC come up in required order; `riscv_acpi_init_gsi_mapping()` parses MADT and `_GSB`; `arch_acpi_add_auto_dep()` derives dependencies from `_PRT` or `_CRS`.
- Dependencies: MADT RISC-V subtable types, ACPI device discovery by HID (`RSCV0001`, `RSCV0002`, `RSCV0006`), resource walking, and `acpi_scan_add_dep()`.
- Integration role: this is the RISC-V arch-specific layer that lets generic ACPI IRQ/resource consumers resolve GSIs back to interrupt-controller firmware nodes and order device probing accordingly.
- Risks: `riscv_acpi_register_ext_intc()` uses list insertion logic that depends on a `node` iterator after the search loop, which is fragile and appears unsafe when the list is empty; pending-range inference for controllers with unknown IRQ counts depends on later insert/update order being correct.
- Study notes: SYSMSI is handled differently from PLIC/APLIC because it has no MADT entries; `_GSB` is the namespace-side anchor used to bind ACPI handles to previously recorded GSI bases.

## `sources/bpf-next/drivers/acpi/riscv/rhct.c`
- Purpose: parses the RISC-V RHCT table to expose per-hart ISA strings and cache-block-operation sizes.
- Important symbols: `acpi_get_riscv_isa()` locates the ISA string for a Linux CPU by first resolving its ACPI UID; `acpi_get_cbo_block_size()` walks all hart-info nodes and accumulates CBOM/CBOZ/CBOP sizes.
- Dependencies: RHCT table structures, `acpi_get_cpu_uid()`, and ACPI table mapping APIs.
- Integration role: runtime/boot-time helper for RISC-V ACPI consumers that need hart ISA metadata or cache block operation sizing.
- Risks: returned ISA pointers refer directly into the mapped RHCT table, so lifetime depends on that mapping staying valid; malformed node offsets are only partially defended against by table-end bounded iteration.
- Study notes: the code supports both early-boot callers passing an explicit table mapping and runtime callers using a cached mapping retained without `acpi_put_table()`.

## `sources/bpf-next/drivers/acpi/riscv/rimt.c`
- Purpose: parses the RISC-V IOMMU Mapping Table (RIMT), registers IOMMU firmware nodes, and translates PCI/platform devices to IOMMU fwspec data.
- Important symbols/configuration: `rimt_iommu_register()` records the fwnode associated with a discovered IOMMU node; `rimt_iommu_configure_id()` maps devices to IOMMUs; `riscv_acpi_rimt_init()` caches the table when `CONFIG_ACPI_RIMT` is enabled.
- Dependencies: ACPI RIMT structures, IOMMU core (`acpi_iommu_fwspec_init`), PCI/platform device APIs, static fwnodes, and device links.
- Integration role: arch-specific ACPI-to-IOMMU translation layer for RISC-V, analogous to IORT-style plumbing on other architectures.
- Risks: the global `rimt_fwnode_list` has no visible unregister path, so removed IOMMU devices could leave stale mappings; ID and node translation mostly trust firmware-provided offsets into `rimt_table`, with only selective overflow/null checks.
- Study notes: platform-device matching can key off ACPI full pathname strings, PCI root-complex matching is segment-based, and PCI ATS support is propagated into `iommu_fwspec` flags when the RIMT root-complex node advertises it.

## `sources/bpf-next/drivers/acpi/sbs.c`
- Purpose: Smart Battery System driver built on the ACPI SMBus host controller, exporting batteries and charger presence through the power-supply framework.
- Important symbols/configuration: module param `cache_time`; core state is `struct acpi_sbs` plus per-slot `struct acpi_battery`; read tables `info_readers[]` and `state_readers[]` define SMBus command-to-field mapping; probe/remove flow is `acpi_sbs_probe()` / `acpi_sbs_remove()`.
- Dependencies: ACPI SMBus HC helpers from `sbshc.h`, power_supply core, platform driver model, and an Apple-machine quirk to skip manager probing.
- Integration role: translates SBS manager/battery/charger SMBus registers into generic battery and AC adapter power-supply devices.
- Risks: cached state can be stale for up to `cache_time`; managerless mode effectively assumes only battery slot 0 is meaningful; callback-driven updates mainly notify on presence/AC changes, not every quantitative state change.
- Study notes: units are scaled from SBS spec fields using battery mode/spec bits; charger presence is inferred from charger status word bit checks, with explicit handling for known bogus `0xffff` implementations.
