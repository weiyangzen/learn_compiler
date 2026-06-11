# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-spear13xx.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-spear13xx.c`
- Purpose: ST SPEAr13xx PCIe host glue driver around a DWC core, handling app-register mode/startup and MSI interrupt forwarding.
- Important symbols/configuration: `struct spear13xx_pcie` holds a separately allocated `dw_pcie`, app base, PHY, and clock. `spear13xx_pcie_start_link()` writes `app_ctrl_0` to select RC mode, enable LTSSM, misc control, and register translation. `spear13xx_pcie_host_init()` fixes the device’s Max Read Request size down to 128 bytes and overrides vendor/device IDs.
- Dependencies: DWC host core, one shared IRQ, a PHY named `pcie-phy`, one clock, and DBI access to PCIe capability registers. APP registers are modeled as `struct pcie_app_reg`.
- Integration role: Probe allocates both wrapper and DWC objects, initializes PHY and clock, optionally forces Gen1 via DT property `st,pcie-is-gen1`, requests the shared IRQ, and calls `dw_pcie_host_init()`. IRQ handler only services MSI via `dw_handle_msi_irq()` and clears app interrupt status.
- Risks: `phy_init()` return value is ignored in probe. There is no remove callback, so clock/PHY cleanup is limited to failure paths and builtin lifetime. The IRQ path uses `BUG_ON(!IS_ENABLED(CONFIG_PCI_MSI))` if MSI status appears, which is aggressive.
- Study notes: This is older-style glue code with manual `dw_pcie` allocation and relatively little lifecycle management compared with newer DWC wrappers.
