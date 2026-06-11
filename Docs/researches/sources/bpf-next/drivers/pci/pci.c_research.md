# Research: sources/bpf-next/drivers/pci/pci.c

Source group: `group-002960-c35e84287b1d`
Grouped report: `Docs/researches/groups/group-002960-c35e84287b1d_research.md`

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
