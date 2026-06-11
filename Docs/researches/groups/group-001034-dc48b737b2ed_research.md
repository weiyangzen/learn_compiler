## `sources/bpf-next/drivers/acpi/pci_link.c`
Purpose: ACPI PCI Interrupt Link driver for `PNP0C0F` devices. It discovers `_PRS`/`_CRS` IRQ routing options, programs `_SRS`, tracks link usage, and applies IRQ balancing heuristics.

Important symbols/configuration:
- `struct acpi_pci_link_irq` stores current IRQ, trigger/polarity, resource type, possible IRQs, and initialization state.
- `struct acpi_pci_link` binds ACPI device, IRQ state, list linkage, and `refcnt`.
- Global policy state: `acpi_link_list`, `acpi_link_lock`, `acpi_irq_balance`, `acpi_isa_irq_penalty[]`, `sci_irq`, `sci_penalty`.
- Boot params via `__setup`: `acpi_irq_isa=`, `acpi_irq_pci=`, `acpi_irq_nobalance`, `acpi_irq_balance`.

Dependencies/integration:
- Consumes ACPI methods `_PRS`, `_CRS`, `_SRS`, `_STA`, `_DIS`.
- Registered through `acpi_scan_add_handler(&pci_link_handler)` and syscore resume hook `irqrouter_syscore`.
- Exported service surface is `acpi_pci_link_allocate_irq()` / `acpi_pci_link_free_irq()` for PCI routing code.

Risks:
- Only `index == 0` is supported; multi-entry link devices are explicitly unsupported.
- `_SRS` vs `_CRS` mismatch is tolerated by overriding firmware-reported state, which hides BIOS inconsistencies.
- Penalty-based balancing is heuristic and ISA-aware, not topology-aware; sharing choices may still be poor.
- `free_irq` reference decrement is disabled under `#ifdef FUTURE_USE`, so disable-on-last-user is effectively dormant.

Study notes:
- Resource walkers terminate on first IRQ-like resource with `AE_CTRL_TERMINATE`.
- Initialization path discovers links, logs active/possible IRQs, then proactively calls `_DIS`; actual enablement is lazy on first allocation.
- Resume reapplies IRQs only for initialized, referenced links.

## `sources/bpf-next/drivers/acpi/pci_mcfg.c`
Purpose: Parses ACPI MCFG, stores ECAM ranges, and resolves PCI config-space mapping and ECAM ops for ACPI PCI roots.

Important symbols/configuration:
- `struct mcfg_entry` stores MCFG segment, bus range, and base physical address.
- `pci_mcfg_list` caches parsed MCFG allocations.
- Under `CONFIG_PCI_QUIRKS`, `struct mcfg_fixup` and `mcfg_quirks[]` override ECAM ops or config resources for known platforms.

Dependencies/integration:
- Uses ACPI table parser via `acpi_table_parse(ACPI_SIG_MCFG, pci_mcfg_parse)`.
- Feeds `pci_mcfg_lookup()` consumers with `cfgres` and `pci_ecam_ops`.
- Depends on `struct acpi_pci_root` fields `segment`, `secondary`, and optional `_CBA`-derived `mcfg_addr`.

Risks:
- Lookup silently uses the last matching list entry for a segment/range; there is no duplicate/conflict handling.
- If firmware supplies no valid base and no quirk fabricates one, lookup fails with `-ENXIO`.
- Quirk matching is strict on OEM IDs/table IDs/revision/segment/bus range; small firmware variations can bypass needed fixups.

Study notes:
- `_CBA` address wins over MCFG table lookup.
- Default ops are `pci_generic_ecam_ops`; quirks can swap both ops and the backing resource window.
- `pci_mcfg_parse()` bulk-allocates an array of entries and links them into `pci_mcfg_list`.

## `sources/bpf-next/drivers/acpi/pci_root.c`
Purpose: ACPI PCI root bridge driver. It discovers root bridges, negotiates `_OSC`, scans root buses, manages hotplug/root resources, and exposes helpers for ACPI↔PCI mapping.

Important symbols/configuration:
- Scan handler `pci_root_handler` matches `PNP0A03`; bridge type is refined later by HID (`PNP0A08` PCIe, `ACPI0016` CXL).
- `_OSC` support/control bit tables plus decode helpers provide logging and negotiation state.
- `struct acpi_pci_root` state is filled in `acpi_pci_root_add()` and used by `pci_acpi_scan_root()` / `acpi_pci_root_create()`.

Dependencies/integration:
- Consumes `_SEG`, `_CRS`, `_BBN`, `_OSC`, and `_CBA`.
- Integrates with DMAR (`dmar_device_add/remove`), PCI core (`pci_create_root_bus`, scans, resource assignment), ACPI IOAPIC hotplug, and ACPI PM notifiers.
- Exports `acpi_is_root_bridge()`, `acpi_pci_find_root()`, and `acpi_get_pci_dev()`.

Risks:
- Missing bus range in `_CRS` falls back to guessed `[BBN-0xFF]` or `[0-0xFF]`, which may mis-size ECAM interpretation.
- Apple path bypasses `_OSC` entirely and assumes OS control.
- `_OSC` failure forces `no_aspm`; firmware/platform feature ownership mismatches can change runtime PCIe behavior substantially.
- Resource validation may merge or discard overlapping windows to fit Linux resource tree semantics, diverging from raw ACPI `_CRS`.

Study notes:
- `acpi_pci_root_create()` is the generic resource-to-host-bridge constructor reused beyond x86.
- Host bridge native feature flags are derived directly from granted `_OSC` bits.
- The code distinguishes boot-time enumeration from hot-add paths for resource survey and IOAPIC handling.

## `sources/bpf-next/drivers/acpi/pci_slot.c`
Purpose: Enumerates ACPI-described PCI slots and registers `struct pci_slot` objects for user-visible slot naming.

Important symbols/configuration:
- `check_sta_before_sun` toggles a DMI-based quirk for evaluating `_STA` before `_SUN`.
- `struct acpi_pci_slot` wraps the created `pci_slot` and list node.
- Global `slot_list` prevents duplicate slot creation across PCI functions sharing a slot.

Dependencies/integration:
- Walks ACPI namespace below a bus bridge using `_ADR`, `_SUN`, optionally `_STA`.
- Creates slots with `pci_create_slot()` and destroys them with `pci_destroy_slot()`.
- DMI quirk table targets Fujitsu PRIMEQUEST systems.

Risks:
- Duplicate prevention keys only on `(bus, device)` and ignores function, intentionally coalescing multifunction slots.
- If `_ADR` or `_SUN` are absent/failing, the node is silently skipped.
- `check_slot()` allocates pathname buffers for debug logging; functional logic does not depend on them.

Study notes:
- Slot numbers come from `_SUN`, while PCI device numbers come from `_ADR >> 16`.
- Bus device reference is held with `get_device()` on registration and dropped on slot removal.
- This is pure enumeration glue, not hotplug control.

## `sources/bpf-next/drivers/acpi/pfr_telemetry.c`
Purpose: ACPI Platform Firmware Runtime Telemetry driver. It exposes firmware telemetry logs to userspace through per-device misc nodes plus `ioctl`/`mmap`.

Important symbols/configuration:
- ACPI `_DSM` GUID `pfrt_log_guid` identifies the telemetry interface.
- `struct pfrt_log_device` holds selected log type/revision/level and miscdevice state.
- Supported DSM functions: set level, get level, get data metadata.
- User ABI comes from `<uapi/linux/pfrut.h>`.

Dependencies/integration:
- Probes ACPI HID `INTC1081` via platform driver.
- Uses `acpi_evaluate_dsm_typed()` and validates returned package layouts before copying into UAPI structs.
- Exposes misc nodes named `pfrtN` with device nodes `acpi_pfr_telemetryN`.

Risks:
- `mmap` maps firmware-provided physical memory directly after minimal validation; correctness relies on DSM metadata.
- IOCTL `SET_INFO` partially applies fields: invalid log level/type/revid inputs are ignored rather than rejected unless DSM call fails.
- Return object shape validation is manual and repetitive; firmware deviations fail with generic errors.

Study notes:
- `GET_DATA_INFO` returns two chunk addresses/sizes plus rollover/reset counters, but `mmap` only uses `chunk2` base and `max_data_size`.
- Writes are disallowed in mappings by clearing `VM_MAYWRITE`.
- Device indices come from `IDA`, released through managed cleanup.

## `sources/bpf-next/drivers/acpi/pfr_update.c`
Purpose: ACPI Platform Firmware Runtime Update driver. It stages firmware update capsules into a firmware-provided buffer and triggers runtime update actions via `_DSM`.

Important symbols/configuration:
- `_DSM` GUID `pfru_guid` plus image-type GUIDs for code injection and driver update capsules.
- `struct pfru_device` tracks revision, index, parent, and miscdevice.
- IOCTLs support capability query, revision selection, and `START_STAGE` / `START_ACTIVATE` / combined action.
- Write path copies a user-provided EFI capsule into a shared communication buffer.

Dependencies/integration:
- Probes ACPI HID `INTC1080`.
- Consumes UEFI capsule headers (`efi_manage_capsule_*`) and UAPI structs from `<uapi/linux/pfrut.h>`.
- Calls `_DSM` query functions for capabilities and communication buffer address before writes.

Risks:
- Capsule parsing in `applicable_image()` assumes the provided buffer contains enough structured data; there is no explicit length walk beyond format-derived offsets.
- `query_capability()` copies variable-length firmware buffers directly into fixed UAPI fields shown only indirectly here; safety depends on struct sizing in the UAPI header.
- Only revision 1 or 2 DSM interfaces are accepted.
- A successful write only means buffer staging plus local version check succeeded, not that update execution has occurred.

Study notes:
- The write path prefilters “downgrade” images by comparing payload runtime/SVN versions against firmware-reported capability data.
- Firmware buffer is mapped with `memremap(..., MEMREMAP_WB)` and fully populated via `copy_from_iter_full()`.
- Activation/staging control is separate from payload upload.

## `sources/bpf-next/drivers/acpi/platform_profile.c`
Purpose: Implements the ACPI/global platform-profile sysfs interface and per-handler class devices for selecting power/performance profiles.

Important symbols/configuration:
- `struct platform_profile_handler` stores visible/hidden choice bitmaps, driver ops, class device, and minor.
- Profile names are fixed by `profile_names[]` and aligned to `enum platform_profile_option`.
- Global synchronization is `profile_lock`; instances are identified via `platform_profile_ida`.
- Exports registration/removal/notify/cycle APIs.

Dependencies/integration:
- Depends on `struct platform_profile_ops` callbacks: mandatory `probe`, `profile_get`, `profile_set`; optional `hidden_choices`.
- Creates a class `platform-profile` plus legacy attributes under `acpi_kobj`: `platform_profile` and `platform_profile_choices`.
- Uses modern cleanup helpers like `guard(mutex)` and `scoped_cond_guard`.

Risks:
- Aggregate legacy interface only allows setting profiles common to all registered handlers; mixed handler capabilities collapse to intersection semantics.
- Hidden choices are excluded from aggregate output except special single-handler handling.
- `platform_profile_cycle()` intentionally skips `custom` and `max-power`, so cycling does not enumerate the full enum space.
- Registration failure after `device_register()` requires careful rollback; this code does it, but ordering matters.

Study notes:
- Per-handler sysfs exposes `name`, `choices`, `profile`; legacy ACPI-level sysfs exposes merged state.
- `platform_profile_notify()` triggers both per-device uevent/sysfs notify and legacy global notify.
- Visibility of the legacy group is dynamic: no registered handlers means attributes are hidden.

## `sources/bpf-next/drivers/acpi/pmic/Kconfig`
Purpose: Kconfig surface for ACPI PMIC operation-region support.

Important symbols/configuration:
- Umbrella option `PMIC_OPREGION` gates most Intel/XPower PMIC ACPI opregion drivers.
- Platform-specific booleans select implementations: `BYTCRC_PMIC_OPREGION`, `CHTCRC_PMIC_OPREGION`, `XPOWER_PMIC_OPREGION`, `BXT_WC_PMIC_OPREGION`, `CHT_WC_PMIC_OPREGION`, `CHT_DC_TI_PMIC_OPREGION`.
- `TPS68470_PMIC_OPREGION` is outside the umbrella and depends on `INTEL_SKL_INT3472`.

Dependencies/integration:
- Options depend on PMIC/MFD drivers such as `INTEL_SOC_PMIC`, `MFD_AXP20X_I2C`, or specific Intel PMIC variants.
- Help text emphasizes these are ACPI operation-region providers needed before dependent devices probe.

Risks:
- Several configs are `bool`, not modules, because opregion handlers must exist early; build-time enablement is therefore architectural.
- Dependency mismatches can silently omit AML-required opregion providers and break dependent devices.

Study notes:
- `TPS68470_PMIC_OPREGION` also covers clocks and regulators for camera modules, not just simple power rails.

## `sources/bpf-next/drivers/acpi/pmic/Makefile`
Purpose: Build wiring for ACPI PMIC opregion drivers.

Important symbols/configuration:
- `intel_pmic.o` is built when `CONFIG_PMIC_OPREGION=y`.
- Each concrete PMIC backend is selected by its corresponding Kconfig symbol.
- `tps68470_pmic.o` is independently keyed off `CONFIG_TPS68470_PMIC_OPREGION`.

Dependencies/integration:
- Establishes the layering where `intel_pmic.o` is shared infrastructure and backend `.o` files provide hardware-specific tables/ops.

Risks:
- Backends rely on `intel_pmic.o`; incorrect Kconfig/Makefile combinations would leave only the core without any concrete provider.

Study notes:
- File layout mirrors the Kconfig split exactly.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic.c`
Purpose: Shared Intel PMIC ACPI opregion infrastructure for power, thermal, register, and MIPI PMIC sequence handling.

Important symbols/configuration:
- Opregion IDs: power `0x8d`, thermal `0x8c`, regs `0x8f`.
- `struct intel_pmic_opregion` bundles mutex, LPAT table, regmap, backend ops/data, and register opregion state machine context.
- `intel_pmic_install_opregion_handler()` installs AML address space handlers based on backend tables.
- `intel_soc_pmic_exec_mipi_pmic_seq_element()` is an exported helper for panel init sequences.

Dependencies/integration:
- Requires backend-supplied `struct intel_pmic_opregion_data` from `intel_pmic.h`.
- Uses ACPI LPAT conversion helpers for raw-temp↔temperature translation.
- Integrates with regmap-backed PMIC drivers and ACPI address space handler APIs.

Risks:
- Global singleton `intel_pmic_opregion` means exported MIPI-sequence execution assumes a single active PMIC context.
- Thermal address classification is heuristic on opregion address ranges, so backend tables must align with those conventions.
- `intel_pmic_regs_handler()` accumulates a two-byte register address in mutable context; AML sequencing assumptions matter.

Study notes:
- Power/thermal handlers validate 32-bit accesses and translate AML reads/writes into backend callbacks.
- Register opregion emulates a small command/data mailbox: write address high/low, write value, then trigger read/write via address `4`.
- Cleanup on install failure removes only handlers that were actually installed.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic.h`
Purpose: Shared backend contract for Intel PMIC opregion implementations.

Important symbols/configuration:
- `struct pmic_table` maps AML opregion addresses to PMIC register/bit semantics.
- `struct intel_pmic_opregion_data` defines backend hooks for power, thermal, policy, MIPI sequence execution, LPAT conversion, and address tables.
- Declares `intel_pmic_install_opregion_handler()`.

Dependencies/integration:
- Backends populate this struct and pass it to the shared core in `intel_pmic.c`.
- Uses `struct regmap` and LPAT conversion table types.

Risks:
- Optional callbacks are common; core code must guard nulls, and feature coverage differs significantly by backend.
- Table semantics vary by backend: `bit` may be a mask, index, or ignored depending on callback implementation.

Study notes:
- This header is the main abstraction boundary between AML-facing infrastructure and PMIC-specific register logic.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_bxtwc.c`
Purpose: Backend for Intel BXT Whiskey Cove PMIC opregions, covering power rails and thermal/policy support.

Important symbols/configuration:
- Large `power_table[]` maps AML addresses to PMIC regulator control registers/bits.
- `thermal_table[]` maps thermal opregion offsets to ADC/alert registers.
- Backend ops implement regulator enable state, raw ADC-to-resistance conversion, auxiliary threshold programming, and thermal policy bits.

Dependencies/integration:
- Installed by builtin platform driver `bxt_whiskey_cove_pmic` on platform ID `bxt_wcove_region`.
- Uses generic Intel opregion core via `intel_pmic_install_opregion_handler()`.

Risks:
- Thermal conversion logic hardcodes `rlsb_array[]` and register packing rules; correctness is platform-specific.
- Power callback interprets some control values as masks with non-boolean meaning (`VR_MODE_*`), so generic “on/off” AML writes rely on backend-specific encoding.
- Documentation comments show address↔rail mapping but no runtime verification.

Study notes:
- LPAT conversion is enabled via `acpi_lpat_raw_to_temp`.
- Thermal table includes both temp channels and policy bits in the same address space, which the shared core distinguishes by address pattern.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_bytcrc.c`
Purpose: Backend for Bay Trail Crystal Cove PMIC opregions, including power, thermal, and policy support.

Important symbols/configuration:
- `PWR_SOURCE_SELECT` is required for power enable semantics.
- `PMIC_A0LOCK_REG` must be unlocked before writing thermal policy enable.
- `power_table[]` and `thermal_table[]` cover a subset of documented rails/sensors; several entries are intentionally missing/commented.

Dependencies/integration:
- Builtin platform driver `byt_crystal_cove_pmic`.
- Uses shared Intel core and exports generic MIPI sequence support through `pmic_i2c_address = 0x6e`.

Risks:
- Some regulators are omitted due to unknown register mappings; AML accesses to those addresses cannot be supported here.
- Power `bit = 0x00` is meaningful because callbacks combine `PWR_SOURCE_SELECT` with `BIT(bit)`; this makes semantics less obvious than mask-based backends.
- Policy updates temporarily modify lock register state and must restore it correctly.

Study notes:
- Raw temperature is 10-bit, split across a register and `reg-1` low bits.
- Generic MIPI PMIC sequence execution falls back to plain `regmap_update_bits()` when I2C address matches the backend’s PMIC address.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtcrc.c`
Purpose: Minimal Cherry Trail Crystal Cove backend mainly to enable generic MIPI PMIC sequence execution.

Important symbols/configuration:
- `intel_chtcrc_pmic_opregion_data` provides only LPAT conversion and `pmic_i2c_address = 0x6e`.
- No power or thermal tables are defined.

Dependencies/integration:
- Builtin platform driver `cht_crystal_cove_pmic`.
- Relies on shared core’s generic register-sequence path rather than implementing rich opregions.

Risks:
- No explicit power/thermal opregion support exists here; AML expectations beyond register-sequence support would not be satisfied.
- Comment explicitly notes lack of documentation.

Study notes:
- This file is intentionally sparse and mainly exists as a compatibility shim for display/panel PMIC sequences.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtdc_ti.c`
Purpose: Backend for Cherry Trail Dollar Cove TI PMIC opregions, covering power and limited thermal reading.

Important symbols/configuration:
- Uses 10-bit BE-packed temperature registers (`PMIC_REG_MASK`, `be16_to_cpu`).
- `chtdc_ti_power_table[]` maps AML power addresses to LDO control registers.
- `chtdc_ti_thermal_table[]` maps a few sensor addresses to GPADC/BPTHERM/DIETEMP registers.

Dependencies/integration:
- Builtin platform driver `cht_dollar_cove_ti_pmic` with platform ID `chtdc_ti_region`.
- After successful opregion install, calls `acpi_dev_clear_dependencies()` on the parent to re-enumerate dependent devices.

Risks:
- No auxiliary temperature threshold or policy callbacks are implemented; thermal opregion coverage is read-only and partial.
- Register format assumptions are endian-sensitive and backend-specific.

Study notes:
- Power state is simply `BIT(0)` in each LDO register.
- Re-enumeration after install is important because AML dependencies may have blocked consumer devices until opregion support existed.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_chtwc.c`
Purpose: Backend for Cherry Trail Whiskey Cove PMIC power opregion and PMIC-sequence support.

Important symbols/configuration:
- Extensive register constant list for control/VSEL registers.
- `power_table[]` maps many AML addresses to regulator control registers; several unknown rails are explicitly omitted.
- Custom `intel_cht_wc_exec_mipi_pmic_seq_element()` composes an address from I2C client + register.

Dependencies/integration:
- Builtin platform driver `cht_whiskey_cove_pmic` with platform ID `cht_wcove_region`.
- Uses shared Intel core; does not provide thermal table/ops.

Risks:
- Thermal/DPTF opregion support is intentionally absent due to missing documentation.
- MIPI sequence helper rejects client/register addresses wider than 8 bits.
- Power updates treat nonzero `on` as register value `1` regardless of multi-bit masks, so correctness depends on those control fields using LSB enable semantics.

Study notes:
- Comments tie support to non-upstream regulator documentation and external patch lineage.
- This backend is a good example of partial opregion implementation: power yes, thermal no.

## `sources/bpf-next/drivers/acpi/pmic/intel_pmic_xpower.c`
Purpose: Backend for XPower AXP288 PMIC opregions, covering power, thermal, GPIO opregion stub, and PMIC-sequence support.

Important symbols/configuration:
- `power_table[]` includes regular rails and special GPIO1-LDO handling via register `0x92`.
- Thermal readings all source from GPADC, with TS-current-source handling around reads.
- `intel_xpower_lpat_raw_to_temp()` clamps raw values to LPAT bounds to tolerate broken firmware tables.
- Installs an additional GPIO address space handler that simply returns `AE_OK`.

Dependencies/integration:
- Depends on `MFD_AXP20X_I2C` and IOSF MBI locking helpers to serialize PUNIT I2C access.
- Builtin platform driver `axp288_pmic_acpi`.
- Uses shared Intel core plus direct ACPI GPIO handler installation.

Risks:
- Correctness depends on carefully switching/restoring TS current source around GPADC reads.
- Several operations require IOSF MBI blocking; failure prevents register access.
- GPIO opregion handler is a stub, so AML expecting functional GPIO semantics is not implemented here.

Study notes:
- GPI1 regulator is not simple bit enable; it uses a 3-bit mode field with explicit ON/OFF encodings.
- PMIC sequence helper only accepts I2C address `0x34`.

## `sources/bpf-next/drivers/acpi/pmic/tps68470_pmic.c`
Purpose: ACPI opregion driver for TI TPS68470 PMIC, exposing power, regulator-value, clock, and clock-frequency address spaces.

Important symbols/configuration:
- Custom table type `struct tps68470_pmic_table` maps opregion slots to regmap registers and masks.
- Four opregion IDs: power `0xB0`, VR value `0xB1`, clock `0xB2`, clock freq `0xB3`.
- `tps68470_pmic_common_handler()` centralizes address lookup, access validation, locking, and read/write dispatch.

Dependencies/integration:
- Depends on TPS68470 MFD reg definitions from `<linux/mfd/tps68470.h>`.
- Builtin platform driver `tps68470_pmic_opregion`.
- Installs handlers directly rather than using `intel_pmic.c`.

Risks:
- Address decoding assumes offsets are contiguous 4-byte slots into each table.
- Power write validation is special-cased to allow `0`, `1`, or `3`, reflecting `S_IO_I2C_EN`; other handlers only check `value <= bitmask`.
- On install failure it destroys handlers but manually destroys the mutex only on the final error path.

Study notes:
- This driver is structurally parallel to the Intel PMIC opregion family but is fully standalone.
- The power, voltage, clock, and frequency tables represent distinct AML address spaces rather than one mixed namespace.

## `sources/bpf-next/drivers/acpi/power.c`
Purpose: Core ACPI Power Resource management. It discovers power-resource objects, tracks reference counts/state, links them to devices, manages wake resources, and exposes sysfs links.

Important symbols/configuration:
- `struct acpi_power_resource` wraps an `acpi_device`, power-resource metadata (`system_level`, `order`), refcount/state, a mutex, and dependent devices.
- `struct acpi_power_resource_entry` is the per-list linkage used in device D-state and wakeup resource lists.
- Global ordered list `acpi_power_resource_list` plus DMI quirks for HP EliteBook and systems that must keep unused resources on.

Dependencies/integration:
- Consumes `_ON`, `_OFF`, `_STA`, `_DSW`, `_PSW`, and package references from `_PRx` / wakeup resource data.
- Integrates with generic ACPI device power state tracking, runtime PM (`pm_request_resume`), and sysfs exposure for power-resource dependencies.
- Exported helpers include extraction/list management, wakeup power control, inferred state computation, and transition routines.

Risks:
- Resource ordering is critical; list add preserves ascending `order`, while power-off walks reverse order.
- State caching (`resource->state`) can become stale and is reset to unknown on method failures.
- Shared resources can runtime-resume dependents when powered on; this is powerful but cross-device side-effect-heavy.
- Quirk paths deliberately violate normal “turn off unused resources” logic for broken firmware.

Study notes:
- `acpi_extract_power_resources()` deduplicates duplicate references inside an ACPI package before creating list entries.
- Wakeup preparation increments `prepare_count`; repeated enable/disable calls are reference-counted.
- `acpi_add_power_resource()` dynamically creates synthetic `acpi_device`s for power-resource objects and attaches a `resource_in_use` sysfs file.

## `sources/bpf-next/drivers/acpi/pptt.c`
Purpose: Parses ACPI PPTT to refine CPU/cache topology, cache properties, heterogeneity tags, and CPU grouping.

Important symbols/configuration:
- Low-level fetch helpers validate relative offsets before casting to processor/cache subtables.
- Core search routines: `acpi_find_processor_node()`, `acpi_find_cache_level()`, `acpi_find_cache_node()`, `acpi_count_levels()`.
- Cached table accessor `acpi_get_pptt()` lazily maps the PPTT once and keeps it for runtime/hotplug use.

Dependencies/integration:
- Consumes ACPI PPTT structures and CPU UIDs via `acpi_get_cpu_uid()`.
- Updates generic cacheinfo via `cache_setup_acpi()`.
- Exposes topology IDs for package/cluster/heterogeneous grouping and cache-id to level/cpumask mapping.

Risks:
- Table parsing is defensive but still assumes structural consistency in several pointer walks.
- Duplicate cache nodes at same level/type only warn; uniqueness may remain ambiguous.
- Some topology semantics depend on table revision: leaf-node detection differs for revision 1 vs newer, cache ID support requires rev 3.
- The code notes limited support for instruction/data-only caches when no other source populated cache type.

Study notes:
- PPTT is modeled as an inverted tree; searches commonly walk parent pointers upward from leaf CPUs.
- `update_cache_properties()` only overwrites fields whose validity bits are set.
- Package/cluster/topology ID APIs often return either ACPI processor IDs or synthetic table offsets depending on validity flags.

## `sources/bpf-next/drivers/acpi/prmt.c`
Purpose: Initializes and services ACPI Platform Runtime Mechanism (PRM) modules/handlers from the PRMT table and exposes an ACPI PlatformRtMechanism opregion handler.

Important symbols/configuration:
- Packed runtime context structs: `prm_mmio_info`, `prm_buffer`, `prm_context_buffer`.
- `struct prm_module_info` stores module GUID/revision, handler array, MMIO ranges, and an `updatable` lock bit.
- `struct prm_handler_info` stores handler GUID plus runtime VA translations of handler/static/parameter buffers.

Dependencies/integration:
- Parses ACPI `PRMT`, then resolves physical→virtual EFI runtime addresses using EFI memory descriptors.
- Installs an ACPI handler for `ACPI_ADR_SPACE_PLATFORM_RT` on `ACPI_ROOT_OBJECT`.
- Exports `acpi_prm_handler_available()` and `acpi_call_prm_handler()`.

Risks:
- `efi_pa_va_lookup()` only searches runtime EFI regions and assumes page-based containment; invalid mappings leave handlers unusable.
- PRM command state uses a boolean `updatable` without locking, so concurrency assumptions are implicit.
- The opregion handler always returns `AE_OK` and communicates errors through the shared PRM buffer status byte, which callers must understand.

Study notes:
- PRMT parsing clones module MMIO metadata into kernel memory and stores handlers in a flexible array.
- `RUN_SERVICE` uses firmware-provided ACPI parameter buffer VA, while exported `acpi_call_prm_handler()` lets kernel callers pass their own buffer pointer.
- Transaction commands model update lock/unlock state in software, not via firmware callbacks.

## `sources/bpf-next/drivers/acpi/proc.c`
Purpose: Implements `/proc/acpi/wakeup`, exposing ACPI wake-capable devices and allowing wake-enable toggling.

Important symbols/configuration:
- `acpi_system_wakeup_device_seq_show()` prints bus ID, sleep state, enable status, and linked physical device nodes.
- `acpi_system_write_wakeup_device()` parses up to 4 chars and toggles wake on matching ACPI bus ID.
- Proc ops are registered by `acpi_sleep_proc_init()`.

Dependencies/integration:
- Reads from `acpi_wakeup_device_list` under `acpi_device_lock`.
- Uses ACPI device↔physical device links and standard wakeup helpers: `device_can_wakeup()`, `device_set_wakeup_enable()`.

Risks:
- User input matching is only first 4 chars of bus ID.
- Writes toggle current state rather than accepting explicit enable/disable commands.
- If an ACPI node lacks a wake-capable primary device, code falls back to linked physical devices.

Study notes:
- Output marks ACPI-valid wake devices with `*`.
- When a device has multiple physical nodes, the proc output emits multiple lines under one ACPI device entry.
- This is an old procfs control surface layered over newer device wakeup APIs.
