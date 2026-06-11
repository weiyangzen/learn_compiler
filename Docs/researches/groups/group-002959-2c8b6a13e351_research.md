## `sources/bpf-next/drivers/pci/pci-acpi.c`
- Purpose: main ACPI-to-PCI integration layer for firmware-described PCI topology, hotplug policy, power states, reset, wake, ECAM discovery, and ACPI companion binding.
- Important symbols: `pci_acpi_dsm_guid`; `_CBA`/`acpi_pci_root_get_mcfg_addr()`; `_DSM` preserve-config via `pci_acpi_preserve_config()`; `_HPX`/`_HPP` parsing and programming (`hpx_type0/1/2/3`, `acpi_run_hpx()`, `pci_acpi_program_hp_params()`); ACPI reset via `pci_dev_acpi_reset()`; ACPI PM helpers such as `acpi_pci_choose_state()`, `acpi_pci_set_power_state()`, `acpi_pci_get_power_state()`, `acpi_pci_wakeup()`, `acpi_pci_need_resume()`.
- Dependencies/config: heavily gated by `CONFIG_ACPI`; ARM64/RISC-V and quirk-only paths add root-resource lookup and ACPI-root scanning; depends on PCI core, hotplug, MSI, PM runtime/QoS, ACPI namespace evaluation, ECAM mapping, IRQ domains.
- Integration role: feeds firmware policy into core PCI enumeration and PM. Root bridge scanning on ARM64/RISC-V uses `pci_acpi_scan_root()`, normal device setup/teardown uses `pci_acpi_setup()`/`pci_acpi_cleanup()`, and host bridge MSI domains are bridged through `pci_msi_register_fwnode_provider()` plus `pci_host_bridge_acpi_msi_domain()`.
- Risks/study notes: ACPI package parsing is strict and firmware-sensitive; `_HPX` type 3 only supports limited config-space locations and ignores DVSEC/vendor-cap cases; bridge D3 decisions depend on `_S0W`, `_PRW`, and `HotPlugSupportInD3`; companion lookup hook is global and serialized by `pci_acpi_companion_lookup_sem`; good study path is root scan -> bus add -> per-device setup -> PM/reset helpers.

## `sources/bpf-next/drivers/pci/pci-bridge-emul.c`
- Purpose: software emulation of a PCI-to-PCI bridge config space, optionally with PCIe capability space, for controllers whose hardware lacks a real root port function.
- Important symbols: register-behavior tables `pci_regs_behavior[]` and `pcie_cap_regs_behavior[]`; `pci_bridge_emul_init()`/`pci_bridge_emul_cleanup()`; config access entry points `pci_bridge_emul_conf_read()` and `pci_bridge_emul_conf_write()`; local SSVID capability handler `pci_bridge_emul_read_ssid()`.
- Dependencies/config: uses the public interface from `pci-bridge-emul.h`; callers supply `struct pci_bridge_emul_ops` callbacks to override base, PCIe, or extended-capability behavior.
- Integration role: provides default in-memory config-space semantics while allowing controller drivers to intercept selected registers; enforces PCI/PCIe-style RO/RW/W1C behavior and capability chaining.
- Risks/study notes: reserved bits are forcibly read as zero, which is correct architecturally but can hide caller mistakes; W1C handling in writes is subtle and split between stored state and callback-visible state; capability placement auto-selection assumes caller-provided offsets do not conflict; comment mentions `pci_sw_bridge_ops` while the actual exported type is `pci_bridge_emul_ops`, which looks like stale commentary.

## `sources/bpf-next/drivers/pci/pci-bridge-emul.h`
- Purpose: exported data structures and API for the bridge emulation helper.
- Important symbols: packed config-space mirrors `struct pci_bridge_emul_conf` and `struct pci_bridge_emul_pcie_conf`; callback vtable `struct pci_bridge_emul_ops`; runtime object `struct pci_bridge_emul`; feature flags `PCI_BRIDGE_EMUL_NO_PREFMEM_FORWARD` and `PCI_BRIDGE_EMUL_NO_IO_FORWARD`.
- Dependencies/config: relies on Linux PCI constants and little-endian field types; no internal locking or lifetime management is defined here.
- Integration role: this header is the ABI between PCI host-controller drivers and the generic emulation logic in `pci-bridge-emul.c`.
- Risks/study notes: structure layout must match config-space offsets exactly; callers must initialize identity/config fields, `ops`, `has_pcie`, and optional capability starts carefully; no concurrency guarantees are documented, so serialization is assumed external.

## `sources/bpf-next/drivers/pci/pci-driver.c`
- Purpose: core PCI bus/driver binding layer, including dynamic IDs, driver matching, probe/remove/shutdown, bus registration, DMA configuration, and default PCI PM integration with the generic driver model.
- Important symbols: dynamic-ID support via `pci_add_dynid()`, `new_id_store()`, `remove_id_store()`; match path `pci_match_device()`; probe pipeline `pci_device_probe()` -> `__pci_device_probe()` -> `pci_call_probe()` -> `local_pci_probe()`; PM callbacks across legacy, system sleep, hibernation, and runtime PM; bus registration via `pci_bus_type` and `pci_driver_init()`.
- Dependencies/config: depends on device core, sysfs driver attrs, runtime PM, suspend/hibernate, CPU hotplug/workqueues, NUMA locality, OF/ACPI DMA helpers, IOMMU default domains, SR-IOV, and optional PCIe port bus registration.
- Integration role: this is the glue between `struct pci_driver` and the Linux driver core. It also supplies default DMA-domain setup, uevents/modalias, VF count reporting, and the full default PM policy for PCI devices unless a driver overrides it.
- Risks/study notes: probe treats positive return values as success with a warning, so buggy drivers can silently bind; dynamic-ID sysfs validation allows only existing `driver_data` values from the static table; PM logic relies on careful `state_saved`, `current_state`, and `skip_bus_pm` invariants; NUMA-aware probing uses a dedicated workqueue and special-cases VFs to avoid nested `work_on_cpu()` behavior.

## `sources/bpf-next/drivers/pci/pci-label.c`
- Purpose: exports firmware-provided human-readable PCI device labels and instance numbers to sysfs, preferring ACPI `_DSM` naming and falling back to SMBIOS type 41.
- Important symbols: ACPI presence check `device_has_acpi_name()`; SMBIOS lookup `find_smbios_instance_string()` with `pci_dev_smbios_attr_group`; ACPI fetch path `dsm_get_label()` plus UTF-16 buffer conversion in `dsm_label_utf16s_to_utf8s()` and `pci_dev_acpi_attr_group`.
- Dependencies/config: ACPI paths require `CONFIG_ACPI` and the shared `pci_acpi_dsm_guid`; SMBIOS paths require `CONFIG_DMI`; exported only through sysfs attribute groups.
- Integration role: supplies optional device identity metadata for userspace naming/orchestration tools without affecting enumeration or driver binding.
- Risks/study notes: malformed or missing DSM packages just suppress attributes; ACPI accepts either string or buffer for the label payload; SMBIOS matching is exact on segment/bus/devfn; SMBIOS attributes are hidden whenever an ACPI naming DSM exists, so ACPI always wins.

## `sources/bpf-next/drivers/pci/pci-mid.c`
- Purpose: tiny Intel MID platform hook that enables alternate PCI power-management helpers on matching x86 MID CPUs.
- Important symbols: global enable bit `pci_mid_pm_enabled`; query wrapper `pci_use_mid_pm()`; pass-through PM helpers `mid_pci_set_power_state()` and `mid_pci_get_power_state()`; CPU match table `lpss_cpu_ids`; init hook `mid_pci_init()`.
- Dependencies/config: x86-only Intel MID headers and `intel_mid_pci_*` platform functions; enabled at `arch_initcall()` time.
- Integration role: acts as a platform switch used elsewhere in the PCI core to route power-state operations to MID-specific implementations.
- Risks/study notes: behavior depends entirely on CPU-family matching and the comment explicitly requires sync with `arch/x86/platform/intel-mid/pwr.c`; wrappers contain no local validation or fallback.

## `sources/bpf-next/drivers/pci/pci-pf-stub.c`
- Purpose: minimal stub PF driver for selected SR-IOV Physical Functions that need binding only to expose generic SR-IOV configuration support.
- Important symbols: whitelist `pci_pf_stub_whitelist[]` (currently Amazon `0x0053`); probe logger `pci_pf_stub_probe()`; `pf_stub_driver` with `sriov_configure = pci_sriov_configure_simple`.
- Dependencies/config: standard PCI module driver framework plus SR-IOV core helper.
- Integration role: lets otherwise driverless PF devices participate in generic VF enable/disable flows by being intentionally claimed by a no-op driver.
- Risks/study notes: functionality is limited to ownership and SR-IOV configuration; any PF-specific management is absent; usefulness is entirely whitelist-driven.

## `sources/bpf-next/drivers/pci/pci-stub.c`
- Purpose: generic reservation driver that binds devices away from their functional drivers, typically for assignment/isolation workflows.
- Important symbols: module parameter `ids` with colon/comma parsing; `stub_driver` with no static `id_table`, trivial `pci_stub_probe()`, and `driver_managed_dma = true`; module init adds dynamic IDs through `pci_add_dynid()`.
- Dependencies/config: relies on PCI dynamic-ID support exposed by the core driver layer; regular module init/exit lifecycle.
- Integration role: administrative tool driver that makes a device claimable by `pci-stub` through boot/module parameters or sysfs `new_id`, without providing actual device services.
- Risks/study notes: invalid `ids` entries only warn and are skipped; because it sets `driver_managed_dma`, generic DMA/IOMMU default-domain setup is bypassed; once bound, the device is effectively withheld from normal drivers.

## `sources/bpf-next/drivers/pci/pci-sysfs.c`
- Purpose: implements the PCI sysfs surface for devices and buses, including scalar attributes, binary config/ROM/resource files, rescans/removal/reset, BAR resizing, and optional mmap/legacy access.
- Important symbols: attribute generators like `pci_config_attr`; device attrs such as `resource`, `irq`, link info, `enable`, `msi_bus`, `d3cold_allowed`; binary config file handlers `pci_read_config()`/`pci_write_config()`; resource-file creation `pci_create_resource_files()` and teardown; ROM access handlers; reset and reset-method controls; `resourceN_resize`; group tables `pci_dev_groups`, `pci_dev_attr_groups`, `pci_bus_groups`, `pcibus_groups`.
- Dependencies/config: broad ties into PM runtime, security lockdown, sysfs bin attributes, VGA arbitration, OF, ACPI-only power attrs, DMI/ACPI naming groups, SR-IOV/AER/ASPM/DOE/TSM optional groups, and arch-dependent legacy/mmap hooks.
- Integration role: this is the primary user-kernel management interface for PCI topology and low-level device access; late init backfills sysfs resource files for already-enumerated devices and creates per-bus legacy files where supported.
- Risks/study notes: many writable interfaces can materially alter hardware state; config writes and resource mmaps are powerful and only partially constrained by capabilities/lockdown; BAR resize temporarily disables memory decode, removes/recreates resource files, and reassigns bus resources; resource exposure is skipped for `non_mappable_bars`; useful study split is scalar attrs vs binary files vs hotplug/reset/resizing controls.
