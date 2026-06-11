# Research: sources/bpf-next/drivers/pci/pci.h

Source group: `group-002960-c35e84287b1d`
Grouped report: `Docs/researches/groups/group-002960-c35e84287b1d_research.md`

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
