# Research: sources/bpf-next/drivers/pci/controller/dwc/pci-keystone.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pci-keystone.c`
- Purpose: TI Keystone/AM65x DesignWare glue driver covering RC and AM654 EP support, with custom application-register programming, MSI/INTx domains, outbound window setup, and SoC-specific MRRS quirks.
- Important symbols/configuration:
  - `struct keystone_pcie` tracks DesignWare pointer, device ID, host IRQs, lane PHYs, application MMIO region, viewport count, mode, and AM6 behavior flag.
  - App registers control LTSSM, DBI overlay (`DBI_CS2`), config-cycle steering (`CFG_SETUP`), MSI status/enable banks, INTx IRQs, and error IRQs.
  - `struct ks_pcie_of_data` selects mode, DWC version, and host/EP ops from DT match data.
- Dependencies:
  - DesignWare host/EP frameworks, irqdomain/chained IRQ APIs, PHY framework, syscon/regmap for mode and ID programming, DT child nodes for `msi-interrupt-controller` and `legacy-interrupt-controller`.
  - ARM-only fault handler for platforms that abort instead of returning `0xffffffff`.
- Integration role:
  - RC path installs custom `pci_ops`, configures outbound translation windows, initializes DBI device/vendor ID, and wires MSI/INTx delivery to DWC IRQ domains.
  - AM654 EP path sets up endpoint BAR layout/page size and platform-specific INTx pulse generation.
  - Global PCI fixup clamps MRRS to 256 or 128 bytes depending on Keystone/AM654 revision.
- Risks:
  - INTx irq-chip callbacks are no-ops; masking/acking is handled at chained-parent level, so debugging requires following both layers.
  - DT child interrupt-controller nodes are effectively required for full RC interrupt support; missing nodes degrade behavior.
  - Probe cleanup manually deletes device links and powers PHYs down; error paths depend on loop index state and optional PHY presence.
- Study notes: compared with other glue drivers, this one leans heavily on application-side interrupt controllers rather than pure DWC MSI logic, and AM654 DBI2 writes require temporary DBI overlay mode.
