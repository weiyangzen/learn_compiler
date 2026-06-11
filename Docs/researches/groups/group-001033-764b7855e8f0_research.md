## `sources/bpf-next/drivers/acpi/nfit/core.c`
- Purpose: main ACPI NFIT/libnvdimm driver core; parses NFIT subtables, translates ACPI DSMs to libnvdimm commands, registers DIMMs/regions, exposes sysfs, handles notifications, and runs ARS poison scrubbing.
- Important symbols/config: module params `force_enable_dimms`, `disable_vendor_specific`, `override_dsm_mask`, `default_dsm_family`, `no_init_ars`, `force_labels`; globals `acpi_descs`, `acpi_desc_lock`, `nfit_wq`; key entry points `acpi_nfit_ctl()`, `acpi_nfit_init()`, `acpi_nfit_desc_init()`, `acpi_nfit_shutdown()`, plus the `add_*()` NFIT table loaders and ARS state machine helpers.
- Dependencies/integration, risks, study notes: tightly coupled to ACPI NFIT table layouts, `_DSM` / `_LS{I,R,W}` methods, libnvdimm region/DIMM registration, and Intel hooks from `intel.c`; visible risk areas are firmware-trust-heavy buffer/status handling, unsupported NFIT deletions on updates, concurrent ARS/workqueue state, and lots of bitmask/protocol branching worth tracing from `acpi_nfit_ctl()` outward.

## `sources/bpf-next/drivers/acpi/nfit/intel.c`
- Purpose: Intel-family NFIT extension layer implementing DIMM security commands and bus/DIMM firmware activation operations on top of generic `ND_CMD_CALL`.
- Important symbols/config: sysfs attribute `firmware_activate_noidle`; exported capability/hooks `intel_fwa_supported()`, `intel_security_ops`, `intel_bus_fw_ops`, `intel_fw_ops`; helper paths build `nd_cmd_pkg` payloads for security state, passphrase changes, overwrite, DIMM arm/disarm, and bus activate.
- Dependencies/integration, risks, study notes: depends on `nfit_mem->dsm_mask`, `acpi_nfit_desc` state caching, and libnvdimm security/fw op contracts; risks are partial status-code translation, stale cached activate state unless `fwa_count` invalidation is followed correctly, and x86-gated security ops changing feature surface by build.

## `sources/bpf-next/drivers/acpi/nfit/intel.h`
- Purpose: Intel NFIT command ABI header defining DSM payload structs, status codes, security bits, and firmware-activate constants shared by `core.c` and `intel.c`.
- Important symbols/config: packed payloads like `nd_intel_smart`, `nd_intel_get_security_state`, `nd_intel_fw_activate_dimminfo`, `nd_intel_bus_fw_activate_businfo`; constants such as `ND_INTEL_PASSPHRASE_SIZE`, `ND_INTEL_STATUS_*`, `ND_INTEL_SEC_STATE_*`, and firmware state/result enums.
- Dependencies/integration, risks, study notes: this is binary-layout-sensitive glue to firmware and libnvdimm op implementations, so packing, field widths, and status-value reuse matter; the overlapping `0x10007` constants for overwrite/query-progress are especially worth noting when following error mapping.

## `sources/bpf-next/drivers/acpi/nfit/mce.c`
- Purpose: machine-check notifier that reacts to uncorrectable memory errors by matching the faulting address against registered NFIT persistent-memory SPAs, recording badranges, notifying regions, and optionally triggering ARS rescans.
- Important symbols/config: `nfit_handle_mce()`, notifier block `nfit_mce_dec`, and exported `nfit_mce_register()` / `nfit_mce_unregister()`.
- Dependencies/integration, risks, study notes: uses global NFIT descriptor lists from `nfit.h` plus x86 MCE helpers; only PM SPAs are considered, alignment is derived from `MCI_MISC_ADDR_LSB()`, and failure paths are best-effort, so this is recovery plumbing rather than authoritative diagnosis.

## `sources/bpf-next/drivers/acpi/nfit/nfit.h`
- Purpose: shared NFIT driver contract header for UUIDs, DSM command masks, ARS/scrub enums, per-table/per-DIMM runtime structs, and exported cross-file interfaces.
- Important symbols/config: UUID strings and `enum nfit_uuids`, Intel command-mask macros, `struct nfit_mem`, `struct nfit_spa`, `struct acpi_nfit_desc`, scrub flags, `NFIT_DIMM_ID_LEN`, and helpers `__to_nfit_memdev()` / `to_acpi_desc()`.
- Dependencies/integration, risks, study notes: this file ties together `core.c`, `intel.c`, and `mce.c`; a lot of behavior depends on implicit bit positions and family-to-UUID aliasing, so when studying call paths it is worth resolving masks/enums here first.

## `sources/bpf-next/drivers/acpi/nhlt.c`
- Purpose: lightweight helper library around the ACPI NHLT audio table for global table acquisition, endpoint lookup, format-config lookup, and digital microphone count inference.
- Important symbols/config: global `acpi_gbl_nhlt` with `empty_nhlt` fallback; exported APIs `acpi_nhlt_get_gbl_table()`, `acpi_nhlt_find_endpoint()`, `acpi_nhlt_find_fmtcfg()`, and `acpi_nhlt_endpoint_mic_count()`.
- Dependencies/integration, risks, study notes: depends on `acpi/nhlt.h` iterator/layout macros and is intentionally read-only; current search is limited to table index 0, missing/short capability blobs fall back to channel-count heuristics, and vendor mic-array validation is purely size-based.

## `sources/bpf-next/drivers/acpi/numa/Kconfig`
- Purpose: build-time feature gating for ACPI NUMA parsing and HMAT support.
- Important symbols/config: `ACPI_NUMA` is a `def_bool NUMA && !X86`; `ACPI_HMAT` depends on `ACPI_NUMA` and selects `HMEM_REPORTING` and `MEMREGION`.
- Dependencies/integration, risks, study notes: this directly controls whether `srat.c` and `hmat.c` participate in the build; visible implication is that HMAT support exists only when the ACPI NUMA core option is active.

## `sources/bpf-next/drivers/acpi/numa/Makefile`
- Purpose: object wiring for the ACPI NUMA subdirectory.
- Important symbols/config: `srat.o` builds under `CONFIG_ACPI_NUMA`; `hmat.o` builds under `CONFIG_ACPI_HMAT`.
- Dependencies/integration, risks, study notes: no logic here, but it confirms `hmat.c` is an optional layer above the SRAT NUMA core rather than a standalone parser.

## `sources/bpf-next/drivers/acpi/numa/hmat.c`
- Purpose: parses HMAT and related SRAT records to model heterogeneous memory performance, caches, initiator/target relationships, generic-port coordinates, and hmem registrations.
- Important symbols/config: globals `targets`, `initiators`, `localities`, `target_lock`; exported helpers `hmat_get_extended_linear_cache_size()` and `acpi_get_genport_coordinates()`; central flow is `hmat_init()` plus locality/cache/proximity parsers and registration helpers.
- Dependencies/integration, risks, study notes: integrates ACPI HMAT/SRAT parsing with node perf attributes, memory tiers, hmem/devdax, hotplug notifiers, and CXL-facing exports; risk areas are revision-sensitive unit normalization, silent ignore of malformed/partial subtables, and global mutable topology state that survives for notifiers.

## `sources/bpf-next/drivers/acpi/numa/srat.c`
- Purpose: ACPI NUMA core that maps proximity domains to Linux nodes, parses SRAT memory/CPU/generic-initiator affinities, applies SLIT distances, and synthesizes nodes for CXL CFMWS ranges when needed.
- Important symbols/config: mapping tables `pxm_to_node_map` / `node_to_pxm_map`, APIs `pxm_to_node()`, `node_to_pxm()`, `acpi_map_pxm_to_node()`, `acpi_numa_init()`, `acpi_get_node()`, `acpi_node_backed_by_real_pxm()`, and weak arch hooks for processor-affinity handling.
- Dependencies/integration, risks, study notes: ties ACPI tables to memblock/NUMA core and optional CXL CEDT parsing; malformed SRAT memory entries can globally disable SRAT use, fake PXMs are created for uncovered CFMWS windows, and revision-specific PXM truncation (`<= 1`) is an important compatibility detail.

## `sources/bpf-next/drivers/acpi/nvs.c`
- Purpose: registers ACPI NVS memory regions and, when ACPI sleep is enabled, allocates/save/restores their contents across suspend/resume.
- Important symbols/config: `acpi_nvs_register()`, `acpi_nvs_for_each_region()`, and under `CONFIG_ACPI_SLEEP` the `suspend_nvs_*` lifecycle over `struct nvs_page`.
- Dependencies/integration, risks, study notes: depends on ACPI sleep infrastructure and iomem mapping helpers from the ACPI core; the implementation chunks unaligned regions into page-backed save records, and the save path mixes `acpi_os_get_iomem()` with `acpi_os_ioremap()` fallback, so mapping lifetime/cleanup is the main study point.

## `sources/bpf-next/drivers/acpi/osi.c`
- Purpose: implements kernel policy for `_OSI` responses, including boot-parameter handling, DMI-based quirks, and runtime ACPICA interface installation/removal.
- Important symbols/config: `acpi_osi_setup()`, `acpi_osi_setup_late()`, `acpi_osi_handler()`, `acpi_osi_is_win8()`, `osi_setup` boot parser, and the DMI quirk table for Windows/Linux/Darwin behavior.
- Dependencies/integration, risks, study notes: integrates with ACPICA global OSI state, DMI matching, and Apple platform detection; visible risk is the duplicated `osi_config` definition in this snippet, plus behavior is highly order-sensitive between default disabling, cmdline overrides, and DMI callbacks.

## `sources/bpf-next/drivers/acpi/osl.c`
- Purpose: the ACPI OS services layer for Linux, covering table/root discovery, iomem mapping cache, interrupt hookup, deferred execution/workqueues, semaphores/spinlocks, generic memory/port/PCI accessors, hotplug scheduling, and multiple ACPI boot-policy knobs.
- Important symbols/config: permanent mapping cache `acpi_ioremaps` with `acpi_os_map_iomem()` / `acpi_os_unmap_iomem()`, SCI install/remove, `acpi_os_execute()`, `acpi_hotplug_schedule()`, `acpi_os_initialize{,1}()`, `acpi_os_terminate()`, and boot params like `acpi_enforce_resources=`, `acpi_os_name=`, `acpi_no_auto_serialize`, `acpi_no_static_ssdt`.
- Dependencies/integration, risks, study notes: this is ACPICA’s Linux shim and touches EFI, security lockdown, PCI, workqueues, IRQs, RCU, and ACPI globals; the most delicate areas are refcounted permanent mappings with RCU teardown, mixed `kmap`/`ioremap` paths, fixed-size `vsprintf` logging, and the many policy side effects hidden behind boot parameters.

## `sources/bpf-next/drivers/acpi/pci_irq.c`
- Purpose: ACPI PCI interrupt routing support that parses `_PRT`, applies DMI quirks, optionally reroutes boot interrupts, resolves link devices or static GSIs, and enables/disables managed PCI IRQs.
- Important symbols/config: `struct acpi_prt_entry`, `acpi_pci_irq_lookup()`, `acpi_pci_irq_enable()`, `acpi_pci_irq_disable()`, `_PRT` walkers `acpi_pci_irq_find_prt_entry()` / `acpi_pci_irq_check_entry()`, and the `prt_quirks[]` table.
- Dependencies/integration, risks, study notes: depends on ACPI namespace/link-device services, PCI swizzling, GSI registration, and ISA fallback paths; key risks are firmware-generated bad `_PRT` data, bridge-derived routing ambiguity, and in-place quirk rewriting of `prt->source` strings guarded only by length checks.
