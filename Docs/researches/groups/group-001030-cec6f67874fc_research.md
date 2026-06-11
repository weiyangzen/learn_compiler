## `sources/bpf-next/drivers/acpi/apei/einj-core.c`
- Purpose: main ACPI EINJ implementation for platform hardware error injection, including ACPI table discovery, firmware interpreter execution, trigger-table handling, parameter validation, and debugfs control surface.
- Important symbols/configuration: `acpi5`, `is_v2`, `param_extension`, `notrigger`; payload structs `set_error_type_with_address`, `einjv2_extension_struct`, `vendor_error_type_extension`; execution path `einj_exec_ctx_init()`, `__einj_get_available_error_type()`, `__einj_error_inject()`, `__einj_error_trigger()`; exported gatekeepers `einj_error_inject()`, `einj_cxl_rch_error_inject()`, `einj_validate_error_type()`, `einj_is_cxl_error_type()`.
- Dependencies: ACPI EINJ/WHEA table parsing, APEI executor/resource helpers from `apei-internal.h`, debugfs, memory mapping helpers, faux device lifecycle, kernel resource APIs, CXL error-type constants.
- Integration role: initializes as faux device `"acpi-einj"`, exposes debugfs knobs under `apei_get_debugfs_dir()/einj`, serializes firmware access with `einj_mutex`, and provides exported APIs used by other code such as CXL-specific injection helpers.
- Risks: firmware-facing paths are heavily table-driven and trust ACPI-provided register scripts; the code contains sanity checks, but malformed lengths/offsets, vendor extensions, or trigger-table resource conflicts remain the main danger area. Memory injections are constrained to non-MMIO ranges unless the dedicated CXL RCH path is used.
- Study notes: focus on the split between ACPI 4 parameter extension vs ACPI 5 `SET_ERROR_TYPE_WITH_ADDRESS`; note how EINJv2 component syndrome data is populated from debugfs into the in-memory parameter buffer immediately before `memcpy_toio()`.

## `sources/bpf-next/drivers/acpi/apei/einj-cxl.c`
- Purpose: CXL-facing wrapper layer around the generic EINJ core, translating CXL port or RCH inputs into the generic injection API.
- Important symbols: `einj_cxl_available_error_type_show()`, `cxl_dport_get_sbdf()`, `einj_cxl_inject_rch_error()`, `einj_cxl_inject_error()`, `einj_cxl_is_initialized()`, plus the `einj_cxl_error_type_string[]` table.
- Dependencies: exported symbols from `einj-core.c`, `struct pci_dev`, CXL namespace exports (`EXPORT_SYMBOL_NS_GPL(..., "CXL")`), ACPI EINJ CXL error bit definitions.
- Integration role: gives CXL code a narrower API that validates error types, derives SBDF for downstream ports, and routes MMIO-base RCH injections through `einj_cxl_rch_error_inject()`.
- Risks: hardcoded flag literals `0x2` and `0x4` correspond to memory/SBDF selection and must stay aligned with core flag definitions; availability reporting only consults `ACPI_EINJ_GET_ERROR_TYPE`, not the v2 path.
- Study notes: this file is thin by design; most semantics live in `einj-core.c`, while this file mainly preserves CXL-specific call shapes and symbol namespace boundaries.

## `sources/bpf-next/drivers/acpi/apei/erst-dbg.c`
- Purpose: misc-device debug interface for ERST persistent error records, intended for testing firmware and kernel ERST support.
- Important symbols/configuration: device `erst_dbg`, max payload `ERST_DBG_RECORD_LEN_MAX`, global buffer `erst_dbg_buf`, ioctl support for `APEI_ERST_CLEAR_RECORD` and `APEI_ERST_GET_RECORD_COUNT`, serialized read/write path under `erst_dbg_mutex`.
- Dependencies: ERST core exports such as `erst_get_record_id_begin()`, `erst_get_record_id_next()`, `erst_read_record()`, `erst_write()`, `erst_clear()`, plus miscdevice and CPER headers.
- Integration role: user space can iterate records by reading `/dev/erst_dbg`, inject raw CPER blobs by writing, and clear/query records with ioctls; open/release bracket record-id iteration state.
- Risks: this is privileged but intentionally sharp-edged. It trusts the written buffer to contain a coherent `cper_record_header` with `record_length == write size`; malformed but internally consistent records can still be persisted.
- Study notes: the read path is robust against concurrent record deletion by retrying on `-ENOENT`, and dynamically resizes its kernel buffer if firmware reports a larger record than expected.

## `sources/bpf-next/drivers/acpi/apei/erst.c`
- Purpose: full ERST implementation for firmware-backed persistent error storage, plus pstore integration for CPER-encoded crash records.
- Important symbols/configuration: `erst_disable`, `erst_erange`, raw-spinlock `erst_lock`, interpreter op table `erst_ins_type[]`, storage operations `__erst_write_to_storage()`, `__erst_read_from_storage()`, `__erst_clear_from_storage()`, public APIs `erst_write()`, `erst_read()`, `erst_read_record()`, `erst_clear()`, and pstore hooks in `erst_info`.
- Dependencies: ACPI ERST tables, APEI executor/resource helpers, CPER structures, pstore, raw spinlocks for NMI/firmware exclusion, vmalloc/kvfree for record-id cache growth.
- Integration role: owns the error log address range mapping, exposes generic ERST services to other kernel code, and optionally registers a pstore backend that stores dmesg/MCE data in CPER-wrapped ERST records.
- Risks: NVRAM mode is stubbed out with `-ENOSYS`; table- and firmware-driven execution can fail late; many paths run under raw spinlock because the ERST range is shared state, so sleepable operations are carefully avoided there.
- Study notes: the record-id cache is a key design piece. Iteration APIs decouple firmware enumeration from consumers, support concurrent readers via refcounting, and compact invalidated IDs only when no iterator is active.

## `sources/bpf-next/drivers/acpi/apei/ghes-nvidia.c`
- Purpose: vendor-specific GHES notifier for NVIDIA CPER sections identified by a custom section GUID.
- Important symbols: `nvidia_sec_guid`, `struct cper_sec_nvidia`, `nvidia_ghes_notify()`, `nvidia_ghes_print_error()`, ACPI match table `"NVDA2012"`, driver `"nvidia-ghes"`.
- Dependencies: GHES vendor notifier API (`devm_ghes_register_vendor_record_notifier()`), ACPI HEST generic data helpers, GUID import/compare helpers, platform-driver plumbing.
- Integration role: registers a notifier during probe; when GHES defers a non-standard CPER section with the NVIDIA GUID, this driver logs the vendor payload fields and register dump.
- Risks: payload parsing assumes the fixed header exists and then separately bounds-checks the trailing `regs[]` array via `struct_size()`. Logging is best-effort only; no recovery action is attempted.
- Study notes: severity is derived from the GHES notifier event number, not from the vendor section’s internal `severity` byte, which is only printed.

## `sources/bpf-next/drivers/acpi/apei/ghes.c`
- Purpose: central GHES implementation for firmware-first hardware error handling across polled, IRQ, SCI/HED, SEA, NMI, and SDEI notification styles.
- Important symbols/configuration: global controls `ghes_disable`, `ghes_edac_force_enable`; pool/caching machinery `ghes_estatus_pool_init()`, `ghes_estatus_cached()`, `ghes_estatus_cache_add()`; core status paths `ghes_read_estatus()`, `ghes_clear_estatus()`, `ghes_proc()`, `ghes_do_proc()`; vendor-notifier API; CXL deferred work FIFOs; SEA/NMI/SDEI-specific enqueue paths.
- Dependencies: ACPI HEST/GHES/CPER helpers, AER, ras/event logging, memory failure handling, fixed mappings, irq_work, gen_pool, kfifo, notifier chains, CXL event/protocol helpers, architecture-specific hooks.
- Integration role: each HEST generic error source becomes a platform device handled here; the driver reads CPER records from firmware memory, prints/throttles them, routes standard sections to subsystem handlers, and defers unsafe work out of NMI-like contexts.
- Risks: concurrency is complex. There are multiple notification domains, RCU-managed source lists, pooled buffers shared with deferred work and dedup caches, and different execution rules for IRQ vs NMI-like contexts. Firmware corruption is contained with repeated size/header checks, but bad records can still cause dropped reporting.
- Study notes: the two major control flows are direct processing (`ghes_proc()`) for sleep-safe contexts and spool-then-irq_work processing for NMI/SEA/SDEI. Also note the explicit separation between standard section handling and deferred non-standard/vendor notification delivery.

## `sources/bpf-next/drivers/acpi/apei/ghes_helpers.c`
- Purpose: helper validation and work-item preparation for CXL CPER protocol error sections.
- Important symbols: `cxl_cper_sec_prot_err_valid()`, `cxl_cper_setup_prot_err_work_data()`.
- Dependencies: CXL event/protocol structures, AER severity mapping, kernel ratelimited logging.
- Integration role: used by GHES CXL paths to reject malformed protocol-error sections and copy the relevant payload/DVSEC/RAS capability data into a deferred work structure.
- Risks: validation is intentionally narrow. It checks required valid bits and exact RAS capability length, but otherwise trusts layout after `prot_err + 1` plus `dvsec_len`.
- Study notes: `cxl_cper_setup_prot_err_work_data()` accepts only a fixed set of agent types and converts GHES severity into AER severity for downstream consumers.

## `sources/bpf-next/drivers/acpi/apei/hest.c`
- Purpose: parses the ACPI HEST table and instantiates GHES platform devices while also handling early CMC firmware-first enablement decisions.
- Important symbols/configuration: `hest_disable`, `hest_tab`, `mces` cache for MCA-related entries, `hest_esrc_len()`, `is_ghes_assist_struct()`, generic parser `apei_hest_parse()`, `hest_parse_ghes_count()`, `hest_parse_ghes()`, `hest_ghes_dev_register()`.
- Dependencies: ACPI HEST structures, GHES pool initialization, platform device creation, architecture hook `arch_apei_enable_cmcff()`.
- Integration role: this is the bridge from firmware table contents to runtime GHES devices. It skips GHES_ASSIST structures tied to MCA sources and prevents duplicate source IDs.
- Risks: parsing is strict and disables HEST on overflow/unknown structural problems. GHES device registration happens before pool initialization completes, so cleanup on errors must unregister already-created devices.
- Study notes: the MCA entry cache is only used to recognize later GHES_ASSIST nodes; no GHES_ASSIST implementation exists here beyond skipping them.

## `sources/bpf-next/drivers/acpi/arm64/Kconfig`
- Purpose: declares ARM64 ACPI feature toggles for this directory.
- Important symbols/configuration: `ACPI_AGDI` depends on `ARM_SDE_INTERFACE`; `ACPI_IORT`, `ACPI_GTDT`, `ACPI_APMT`, `ACPI_MPAM` are bools without prompts except AGDI.
- Dependencies: Kconfig-level only; controls object inclusion in the matching `Makefile`.
- Integration role: `ACPI_AGDI` is the only user-visible option here, enabling parsing and handling of the AGDI table.
- Risks: hidden bools mean enablement is likely selected elsewhere; understanding effective build coverage requires tracing higher-level Kconfig.
- Study notes: AGDI’s help text makes its operational model explicit: parse table and listen for a diagnostic dump/reset command.

## `sources/bpf-next/drivers/acpi/arm64/Makefile`
- Purpose: build manifest for ARM64 ACPI support objects.
- Important symbols/configuration: conditional objects `agdi.o`, `apmt.o`, `ffh.o`, `gtdt.o`, `iort.o`, `mpam.o`, `cpuidle.o`, `amba.o`; unconditional `dma.o`, `init.o`, `thermal_cpufreq.o`.
- Dependencies: Kconfig symbols such as `CONFIG_ACPI_AGDI`, `CONFIG_ACPI_FFH`, `CONFIG_ARM_AMBA`.
- Integration role: shows which subsystems are optional vs always built into the ARM64 ACPI codepath.
- Risks: none in isolation, but this file defines which features can exist at runtime even if init functions are conditionally called elsewhere.
- Study notes: `init.o` is unconditional and dispatches selected feature initializers; `thermal_cpufreq.o` is always built.

## `sources/bpf-next/drivers/acpi/arm64/agdi.c`
- Purpose: ARM64 handler for the ACPI AGDI table, supporting either SDEI-based or interrupt-based fatal diagnostic/reset signaling.
- Important symbols/configuration: `struct agdi_data`, `agdi_sdei_probe()`, `agdi_interrupt_probe()`, NMI/IRQ handlers that immediately panic, platform driver `"agdi"`, `acpi_agdi_init()`.
- Dependencies: ACPI AGDI table access, SDEI APIs, GSI registration, NMI/IRQ request helpers, platform-device registration.
- Integration role: parses the AGDI table once at init, creates a platform device carrying the signaling data, and binds it to a small platform driver that registers the actual SDEI event or interrupt.
- Risks: all handlers terminate the system via `nmi_panic()`/`panic()`. Removal paths must unwind either SDEI or IRQ/NMI registration correctly; interrupt probing first attempts NMI and falls back to normal IRQ.
- Study notes: the platform device is registered before the platform driver. If driver registration fails, the device is unregistered immediately.

## `sources/bpf-next/drivers/acpi/arm64/amba.c`
- Purpose: ACPI scan handler that instantiates AMBA devices for selected ACPI IDs on ARM64.
- Important symbols/configuration: supported HID list `ARMH0061` and `ARMH0330`, `amba_register_dummy_clk()`, `amba_handler_attach()`, scan handler `amba_handler`.
- Dependencies: ACPI enumeration/resource APIs, AMBA bus APIs, clock framework.
- Integration role: during ACPI scan it converts matched ACPI nodes into `amba_device` instances, harvesting the first MEM resource and up to `AMBA_NR_IRQS` interrupts, and optionally parenting them under an already materialized parent physical device.
- Risks: only the first memory resource is used; extra MEM resources are ignored. Dummy clock registration is global and unconditional once `acpi_amba_init()` runs.
- Study notes: device creation is skipped when the ACPI node already has a physical node attached, avoiding duplicate enumeration.

## `sources/bpf-next/drivers/acpi/arm64/apmt.c`
- Purpose: parses the ARM APMT table and creates platform devices for CoreSight architectural PMU blocks.
- Important symbols/configuration: `DEV_NAME` `"arm-cs-arch-pmu"`, `apmt_table`, `apmt_init_resources()`, `apmt_add_platform_device()`, `apmt_init_platform_devices()`, `acpi_apmt_init()`.
- Dependencies: ACPI APMT structures, GSI registration, platform-device resource/data APIs, static ACPI fwnode allocation.
- Integration role: preserves the APMT table mapping for runtime node-pointer use, converts each APMT node into a platform device with page resources plus optional overflow IRQ, and attaches a unique static fwnode.
- Risks: table lifetime is intentionally extended by not calling `acpi_put_table()` on success; node pointers stored in platform data therefore depend on that contract. Partial failures abort enumeration.
- Study notes: the per-device platform data is a copied pointer to the original table node, not a deep copy of node contents.

## `sources/bpf-next/drivers/acpi/arm64/cpuidle.c`
- Purpose: ARM64 ACPI FFH LPI validation and PSCI-backed entry helpers for CPU idle.
- Important symbols/configuration: `psci_acpi_cpu_init_idle()`, `acpi_processor_ffh_lpi_probe()`, `acpi_processor_ffh_lpi_enter()`, `ARM64_LPI_IS_RETENTION_STATE()`.
- Dependencies: ACPI processor/LPI data, PSCI operations and power-state validation, CPU PM idle entry macros.
- Integration role: validates that ACPI LPI states encode legal PSCI `power_state` values and provides the entry callback used by ACPI processor idle code.
- Risks: only lower 32 bits of the LPI address are accepted as PSCI state, per FFH spec; invalid platform tables cause probe failure rather than silent fallback.
- Study notes: `arch_flags == 0` is treated as retention and uses the retention-specific idle-entry macro.

## `sources/bpf-next/drivers/acpi/arm64/dma.c`
- Purpose: ARM64 ACPI DMA setup helper for devices, combining generic ACPI DMA ranges with IORT-derived limits.
- Important symbols/configuration: `acpi_arch_dma_setup()`.
- Dependencies: ACPI DMA range lookup, IORT DMA limit lookup, generic DMA mask helpers.
- Integration role: normalizes `dma_mask`, populates `dma_range_map` when firmware describes one, and clamps `dma_mask`/`coherent_dma_mask`/`bus_dma_limit` to the tightest discoverable limit.
- Risks: if bus code forgot to initialize `dma_mask`, the function coerces it to `coherent_dma_mask` but emits a warning. Existing `dma_range_map` short-circuits all further work.
- Study notes: fallback to `iort_dma_get_ranges()` only happens when `acpi_dma_get_range()` returns `-ENODEV`, not on arbitrary failures.

## `sources/bpf-next/drivers/acpi/arm64/ffh.c`
- Purpose: ARM64 architecture backend for ACPI FFH operation regions, translating FFH accesses into SMCCC fast calls.
- Important symbols/configuration: `struct acpi_ffh_data`, `acpi_ffh_address_space_arch_setup()`, `acpi_ffh_address_space_arch_handler()`, `acpi_ffh_smccc_owner_allowed()`.
- Dependencies: ACPI FFH metadata, ARM SMCCC 1.2+, SMC vs HVC conduit detection, SMCCC invocation helpers.
- Integration role: allocates per-region context recording call metadata and selected conduit, then handles either 32-bit (`offset == 0`) or 64-bit (`offset == 1`) FFH invocations against the supplied buffer.
- Risks: rejects non-fast calls, disallowed owner ranges, oversized payloads, unsupported offsets, or systems below SMCCC 1.2. The handler mutates the caller’s buffer in place with returned register values.
- Study notes: `memcpy(ffh_ctxt, handler_ctxt, sizeof(ffh_ctxt->info))` copies only the `info` prefix into the freshly allocated context, leaving function pointers intact.

## `sources/bpf-next/drivers/acpi/arm64/gtdt.c`
- Purpose: ARM64 GTDT parser used both for architectural timer setup helpers and later platform-device creation for SBSA watchdogs and MMIO timers.
- Important symbols/configuration: descriptor `acpi_gtdt_desc`, iterators `platform_timer_valid()` / `for_each_platform_timer`, helpers `acpi_gtdt_map_ppi()`, `acpi_gtdt_c3stop()`, `acpi_gtdt_init()`, `gtdt_parse_timer_block()`, `gtdt_import_sbsa_gwdt()`, `gtdt_platform_timer_init()`.
- Dependencies: ACPI GTDT table structures, GSI registration, arch timer structures, platform-device APIs.
- Integration role: caches GTDT layout for early timer code, later reacquires a permanent mapping to enumerate platform timers, registering `"sbsa-gwdt"` and `"gtdt-arm-mmio-timer"` devices.
- Risks: parser contains substantial firmware-shape validation; malformed frame counts, duplicate frame numbers, or invalid IRQ mapping abort a timer block and unwind registered GSIs.
- Study notes: the comment around `gtdt_platform_timer_init()` is important: early ACPI table mappings may be temporary, so GTDT parsing is reinitialized before late platform-device enumeration.

## `sources/bpf-next/drivers/acpi/arm64/init.c`
- Purpose: top-level ARM64 ACPI architecture init dispatcher for optional subsystems in this directory.
- Important symbols/configuration: `acpi_arch_init()`.
- Dependencies: `init.h` declarations and Kconfig/`IS_ENABLED()` gates.
- Integration role: calls AGDI, APMT, IORT, and AMBA initializers in that order when the corresponding features are built.
- Risks: only features listed here run from this hook; GTDT and MPAM use their own initcall paths elsewhere.
- Study notes: this file is intentionally tiny; the real subsystem lifecycles are split between this dispatcher and each file’s own initcall strategy.

## `sources/bpf-next/drivers/acpi/arm64/init.h`
- Purpose: local header declaring ARM64 ACPI init entry points used by `init.c`.
- Important symbols/configuration: prototypes for `acpi_agdi_init()`, `acpi_apmt_init()`, `acpi_iort_init()`, `acpi_amba_init()`.
- Dependencies: only `<linux/init.h>`.
- Integration role: provides the minimal cross-file interface for ARM64 ACPI init sequencing.
- Risks: none in isolation.
- Study notes: absence of GTDT/MPAM declarations matches their self-contained initcall-based registration instead of dispatch through `acpi_arch_init()`.

## `sources/bpf-next/drivers/acpi/arm64/iort.c`
- Purpose: large ARM64 ACPI IORT implementation covering device-to-IOMMU/MSI translation, platform-device creation for SMMUs/PMCGs, DMA limits, and reserved-region discovery.
- Important symbols/configuration: persistent `iort_table`; node/fwnode association helpers (`iort_set_fwnode()`, `iort_get_fwnode()`); translation core (`iort_node_map_id()`, `iort_node_map_platform_id()`); public APIs such as `iort_msi_map_id()`, `iort_msi_xlate()`, `iort_iommu_configure_id()`, `iort_dma_get_ranges()`, `iort_iommu_get_resv_regions()`, `acpi_iort_dma_get_max_cpu_address()`; platform-device config tables for SMMUv3/SMMU/PMCG.
- Dependencies: ACPI IORT table structures, IRQ/GSI APIs, IOMMU core, PCI, DMA configuration, ACPI static fwnodes, irq domains, optional SMMU/SMMUv3 drivers.
- Integration role: this is the ARM64 firmware-to-kernel topology translator. It maps named components, IWB nodes, PCI root complexes, SMMUs, ITS groups, PMCGs, RMR nodes, and DMA limits into runtime kernel objects and lookup services.
- Risks: complexity is high, especially around ID mapping semantics and firmware quirks. The code explicitly handles `id_count` off-by-one ambiguity, invalid special mapping indexes, overlapping mappings, and malformed node traversal. Some paths intentionally keep the ACPI table permanently mapped because platform data stores raw node pointers.
- Study notes: separate the file mentally into four layers: fwnode/domain bookkeeping, ID translation algorithms, runtime query APIs for DMA/MSI/IOMMU, and late platform-device instantiation for IORT-described hardware blocks.

## `sources/bpf-next/drivers/acpi/arm64/mpam.c`
- Purpose: parses the ACPI MPAM table and registers one platform device per MSC, leaving resource discovery details for the MPAM driver.
- Important symbols/configuration: interrupt flag macros, `_is_ppi_partition()`, `acpi_mpam_register_irq()`, `acpi_mpam_parse_resources()`, `parse_msc_pm_link()`, `acpi_mpam_parse_msc()`, `acpi_mpam_parse()`, `acpi_mpam_count_msc()`.
- Dependencies: ACPI MPAM structures, MPAM core APIs like `mpam_ris_create()`, platform devices, ACPI processor/container discovery, software-node properties.
- Integration role: converts ACPI MSC entries into `"mpam_msc"` platform devices with MMIO or PCC configuration, optional IRQs, `arm,not-ready-us`, and optional `cpu_affinity`, while also exposing a count helper for sizing the MPAM subsystem.
- Risks: reserved fields cause the MSC to be skipped for safe parsing while still counting toward total MSCs, intentionally preventing full driver enablement when firmware looks unfamiliar. Partitioned interrupts are logged as unsupported.
- Study notes: resource parsing is separate from device parsing. The platform device stores a copy of the raw MSC table entry so later code can inspect controlled resources and functional dependencies.

## `sources/bpf-next/drivers/acpi/arm64/thermal_cpufreq.c`
- Purpose: ARM64 SoC-specific override for ACPI thermal CPU frequency reduction percentage.
- Important symbols/configuration: `SMCCC_SOC_ID_T241`, `acpi_arch_thermal_cpufreq_pctg()`.
- Dependencies: ACPI export boundary and `arm_smccc_get_soc_id_version()` via the included internal header chain.
- Integration role: returns `5` for NVIDIA Tegra241 and `0` otherwise, allowing architecture-specific throttling policy adjustments.
- Risks: hardcoded match on a single SoC ID; behavior for all other platforms is “no override”.
- Study notes: the function is exported, so other ACPI thermal code can query it without embedding SoC checks.
