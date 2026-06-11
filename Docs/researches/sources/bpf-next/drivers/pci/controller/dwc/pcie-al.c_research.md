# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-al.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-al.c`
- Purpose: Amazon Annapurna Labs PCIe support split into two roles: ACPI ECAM quirk support (`al_pcie_ops`) and DT-based DesignWare host glue for Alpine controllers.
- Important symbols/configuration:
  - ACPI path (`CONFIG_ACPI && CONFIG_PCI_QUIRKS`) defines `struct al_pcie_acpi`, maps root-port DBI resources, and overrides root-bus `map_bus` so only devfn 0 is reachable on the root bus.
  - DT path (`CONFIG_PCIE_AL`) defines `struct al_pcie`, controller revision detection, outbound config-target bus programming, and child bus config-space mapping.
  - Revision-dependent register offsets are selected via device-ID decode from controller registers.
- Dependencies:
  - ACPI helpers `acpi_get_rc_resources()` and generic ECAM ops.
  - DWC host init on DT path; DT resources named `"config"` and `"controller"`.
- Integration role:
  - ACPI side supplies nonstandard ECAM accessors for controllers that use generic `pci_root.c` but need DBI special handling.
  - DT side configures bus-number steering across a limited ECAM window by combining ECAM address bits with controller-side target-bus registers.
- Risks:
  - DT path assumes outbound config preparation based on bridge bus-window resources; missing bus window yields `-ENODEV`.
  - Target-bus logic caches and rewrites controller registers as bus numbers change; this is a subtle deviation from flat ECAM behavior.
- Study notes: this file is unusual because one object serves both standalone ACPI quirk logic and a full DT glue driver; the Makefile comments explain why it may be compiled even without `CONFIG_PCIE_AL`.
