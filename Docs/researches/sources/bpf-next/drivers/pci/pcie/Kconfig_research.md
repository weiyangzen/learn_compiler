# Research: sources/bpf-next/drivers/pci/pcie/Kconfig

Source group: `group-002960-c35e84287b1d`
Grouped report: `Docs/researches/groups/group-002960-c35e84287b1d_research.md`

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
