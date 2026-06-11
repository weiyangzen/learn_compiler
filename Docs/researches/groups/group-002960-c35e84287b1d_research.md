## `sources/bpf-next/drivers/pci/pci.c`
Purpose: this is the main PCI core service implementation file. In the visible subset it owns common device capability discovery, power-management transitions, PME wake handling, save/restore of config state, device enable/disable, reset orchestration, BAR/resource reservation, PCIe link/bandwidth helpers, resource-alignment policy, and `pci=` early-boot parameter parsing. It exports many APIs used by drivers and by other PCI core submodules.

Important symbols/configuration:
- Global policy/state: `pci_power_names[]`, `pci_pci_problems`, `pci_pm_d3hot_delay`, hotplug sizing globals (`pci_hotplug_*`), `pcie_bus_config`, `pci_dfl_cache_line_size`, `pci_cache_line_size`, `pci_early_dump`, `pcie_ari_disabled`, `pcie_ats_disabled`, `pci_bridge_d3_disable`, `pci_bridge_d3_force`.
- Capability walkers and readers: `pci_find_capability()`, `pci_bus_find_capability()`, `pci_find_next_ext_capability()`, `pci_find_vsec_capability()`, `pci_find_dvsec_capability()`, `pci_get_dsn()`, HT capability helpers, EA parsing via `pci_ea_init()` / `pci_ea_read()`.
- Power management core: `pci_update_current_state()`, `pci_platform_power_transition()`, `pci_power_up()`, `pci_set_power_state()`, `pci_prepare_to_sleep()`, `pci_back_from_sleep()`, `pci_finish_runtime_suspend()`, `pci_dev_run_wake()`, `pci_pm_init()`.
- PME path: polling list globals (`pci_pme_list`, `pci_pme_work`), `pci_check_pme_status()`, `pci_pme_active()`, `pci_pme_wakeup_bus()`, `pci_enable_wake()`.
- State preservation: `pci_save_state()`, `pci_restore_state()`, `pci_store_saved_state()`, `pci_load_saved_state()`, capability save-buffer allocation helpers.
- Reset framework: `pci_reset_fn_methods[]`, `pci_init_reset_methods()`, `pci_reset_function*()`, FLR/AF/PM/bus/CXL reset helpers, slot/bus lock/save/restore helpers.
- Resource APIs: `pci_request_region(s)`, `pci_release_region(s)`, `pci_ioremap_bar()`, `pci_find_parent_resource()`, `pci_select_bars()`, resource alignment sysfs and `pci_reassigndev_resource_alignment()`.
- PCIe link/runtime helpers: `pcie_retrain_link()`, `pcie_wait_for_link()`, `pcie_bandwidth_available()`, `pcie_set_readrq()`, `pcie_set_mps()`, `pci_enable_atomic_ops_to_root()`.
- Boot parsing: `pci_setup()` handles `nomsi`, `noats`, `noaer`, `earlydump`, `realloc`, `nodomains`, `noari`, `notph`, `resource_alignment=`, `ecrc=`, hotplug sizing knobs, `pcie_bus_*`, `disable_acs_redir=`, `config_acs=`. `pci_realloc_setup_params()` later duplicates early-init string storage.

Dependencies/integration:
- Heavily depends on Linux PM/runtime PM, ACPI, OF, DMI, MSI, IOMMU, ASPM, AER, hotplug, SR-IOV, ATS/PRI/PASID, CXL DVSEC, logic PIO, and PCI config-space access helpers.
- Uses many weak arch hooks (`pcibios_*`, `pci_address_to_pio()`, `pci_ext_cfg_avail()`, `pci_real_dma_dev()`) so arch/platform code can override behavior.
- Acts as the central implementation behind prototypes in `drivers/pci/pci.h` and the public PCI API in `include/linux/pci.h`.

Risks:
- Ordering is critical: power transitions, save/restore ordering, reset IOMMU prepare/done pairing, and bridge/child restore sequencing are all hardware-sensitive.
- Concurrency is non-trivial: uses device locks, `pci_bus_sem`, `pci_slot_mutex`, PME list mutex, runtime PM refs, and atomic enable counts; misuse can cause races or inaccessible config space.
- User-controlled boot params (`disable_acs_redir=`, `config_acs=`, `resource_alignment=`) can materially alter isolation/resource behavior; parsing paths are permissive but error-prone if malformed.
- Many paths deliberately tolerate broken firmware/hardware with quirks and fallbacks, so behavior may differ by topology and config-space accessibility.

Study notes:
- Read this by subsystem, not top-to-bottom: capability search, PM, save/restore, enable/disable, reset, resources, then boot params.
- The reset stack is especially important: probe methods are collected into `dev->reset_methods[]`, then `pci_reset_function*()` wraps save/disable, method dispatch, and restore.
- PM state is split between native PCI PM registers and platform hooks; `pci_target_state()` and `__pci_enable_wake()` are the decision points for suspend/runtime flows.

## `sources/bpf-next/drivers/pci/pci.h`
Purpose: internal PCI-core header for `drivers/pci/*`. It defines core constants/macros, internal helper APIs, subsystem feature hooks, capability save-state structures, and many `CONFIG_*`-gated stubs so the core can call optional PCIe/ACPI/OF/AER/IOV functionality without pervasive `#ifdef`s in `.c` files.

Important symbols/configuration:
- Core limits/timeouts: `MAX_NR_DEVFNS`, `PCI_FIND_CAP_TTL`, `PCIE_LINK_RETRAIN_TIMEOUT_MS`, PCIe reset/PM timing constants, `PCI_PM_D2_DELAY`, `PCI_PM_D3HOT_WAIT`, `PCI_PM_D3COLD_WAIT`.
- Capability walkers: macro implementations `PCI_FIND_NEXT_CAP(...)` and `PCI_FIND_NEXT_EXT_CAP(...)`. Both include TTL/loop protection, which is central to safe config-space traversal on broken hardware.
- Save-state structures: `struct pci_cap_saved_data`, `struct pci_cap_saved_state`; used by `pci_save_state()`/`pci_restore_state()` in `pci.c`.
- Inline policy helpers: `pci_power_manageable()`, `pcie_downstream_port()`, `pci_no_d1d2()`, `pci_bar_index_is_valid()`, `pci_resource_num()`, `pci_dev_set_io_state()`, `pci_dev_*` flag helpers.
- PCIe link-speed conversion macros: `PCIE_LNKCAP_SLS2SPEED`, `PCIE_LNKCAP2_SLS2SPEED`, `PCIE_LNKCTL2_TLS2SPEED`, `PCIE_SPEED2MBS_ENC`, plus `pcie_dev_speed_mbps()`.
- Reset API contracts: `pci_reset_supported()`, `pci_init_reset_methods()`, `struct pci_reset_fn_method`, `pci_reset_fn_methods[]`.
- Large prototype surface for optional subsystems: DOE, NPEM, IDE, TSM, AER, DPC, RCEC, ATS, PRI, PASID, IOV, TPH, PTM, ASPM, ECRC, ACPI, OF, MSI, CardBus.

Dependencies/integration:
- Includes `linux/pci.h` and `trace/events/pci.h`, then exposes internal interfaces consumed across PCI core compilation units.
- `CONFIG_*` sections provide either real declarations or inline no-op/error stubs, which keeps callers simple and encodes feature boundaries in one place.
- The config-address macros (`PCI_CONF1_*`) support architecture-specific config-space access code elsewhere.

Risks:
- Macro-heavy capability walkers are powerful but easy to misuse; callers must provide correct `read_cfg` function families and start offsets.
- Many semantics depend on `CONFIG_*`; reading call sites without noticing stubbed behavior can lead to wrong assumptions about runtime effects.
- Internal helpers assume `struct pci_dev.resource[]` ownership and topology invariants; misuse outside PCI core would be dangerous.

Study notes:
- Treat this as the map for `pci.c`: most major exported/internal routines visible there are declared here.
- The `CONFIG_*` blocks show PCI subsystem decomposition clearly: power/error/reset/resource logic in `pci.c`, specialized capability state in feature-specific files.
- The inline helpers around D-states, link types, and device flags are small but define core policy assumptions used throughout the driver.

## `sources/bpf-next/drivers/pci/pcie/Kconfig`
Purpose: Kconfig menu for PCIe port-bus-related features. It controls which PCIe service drivers and policies are compiled/enabled, especially hotplug, AER, ASPM, PME, DPC, PTM, and EDR.

Important symbols/configuration:
- `PCIEPORTBUS`: top-level PCIe Port Bus support gate; required for service drivers.
- `HOTPLUG_PCI_PCIE`: native PCIe hotplug driver; depends on `HOTPLUG_PCI && PCIEPORTBUS`.
- `PCIEAER` and `PCIEAER_INJECT`: AER handling and software error injection.
- `PCIE_ECRC`: OS override of ECRC policy.
- `PCIEASPM`: enables OS ASPM control, with choice defaults:
  - `PCIEASPM_DEFAULT`
  - `PCIEASPM_POWERSAVE`
  - `PCIEASPM_POWER_SUPERSAVE`
  - `PCIEASPM_PERFORMANCE`
- `PCIE_PME`: `def_bool y` when `PCIEPORTBUS && PM`.
- `PCIE_DPC`: downstream port containment support.
- `PCIE_PTM`: precision time measurement.
- `PCIE_EDR`: ACPI-assisted Error Disconnect Recover, gated by `PCIE_DPC && ACPI`.

Dependencies/integration:
- This file drives which stubs vs real implementations from `pci.h`/PCIe source files are active.
- Defaults indicate USB4/Thunderbolt-related bias: `PCIEPORTBUS` and hotplug default to `y` when `USB4` is set.

Risks:
- Feature interactions matter: `PCIE_EDR` requires both DPC and ACPI; `PCIE_ECRC` depends on AER; `PCIE_PME` silently follows PM support.
- ASPM default-policy choice affects runtime power/performance behavior globally, not per-device.

Study notes:
- Read this alongside `drivers/pci/pcie/Makefile`: Kconfig decides which objects become relevant.
- For PM/reset/error-flow study, `PCIEAER`, `PCIE_DPC`, `PCIE_PME`, `PCIEASPM`, and `PCIE_EDR` are the key toggles.

## `sources/bpf-next/drivers/pci/pcie/Makefile`
Purpose: build wiring for PCIe core/service objects under `drivers/pci/pcie`.

Important symbols/configuration:
- `pcieportdrv-y := portdrv.o rcec.o` defines the composite `pcieportdrv` object.
- `obj-$(CONFIG_PCIEPORTBUS) += pcieportdrv.o bwctrl.o` means enabling port-bus support pulls in the generic port driver and bandwidth-control support.
- Always-built here: `obj-y += aspm.o`.
- Feature-gated objects:
  - `CONFIG_PCIEAER`: `aer.o err.o tlp.o`
  - `CONFIG_CXL_RAS`: `aer_cxl_rch.o`
  - `CONFIG_PCIEAER_INJECT`: `aer_inject.o`
  - `CONFIG_PCIE_PME`: `pme.o`
  - `CONFIG_PCIE_DPC`: `dpc.o`
  - `CONFIG_PCIE_PTM`: `ptm.o`
  - `CONFIG_PCIE_EDR`: `edr.o`

Dependencies/integration:
- This is the build-level realization of `pcie/Kconfig`.
- It shows `aspm.o` is not gated by `CONFIG_PCIEPORTBUS` in this Makefile snippet, which matches the PCI core’s need for ASPM helpers even outside the port driver path.

Risks:
- Object inclusion is highly config-sensitive; understanding a runtime symbol requires checking both this file and the corresponding `CONFIG_*` in Kconfig.
- `pcieportdrv` being a multi-object composite means symbol ownership may be less obvious during navigation.

Study notes:
- Use this file as a quick “where is the implementation likely located?” index for PCIe subfeatures referenced from `pci.c`/`pci.h`.
- The separation between always-built `aspm.o` and `CONFIG_PCIEPORTBUS`-gated service drivers is an important architectural clue.
