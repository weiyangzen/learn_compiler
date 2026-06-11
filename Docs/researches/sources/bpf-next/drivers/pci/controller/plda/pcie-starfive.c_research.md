# Research: sources/bpf-next/drivers/pci/controller/plda/pcie-starfive.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/plda/pcie-starfive.c`
- Purpose: StarFive JH7110 PCIe host driver built on the PLDA core, adding SoC-specific syscon, reset, clock, PHY, GPIO, regulator, and PM handling.
- Important symbols: `struct starfive_jh7110_pcie` embeds `plda_pcie_rp`; `starfive_pcie_host_init()` performs all SoC-specific RC programming before handing normal operation to PLDA; custom `starfive_pcie_config_read/write()` hide RC BAR0/1 from config space.
- Dependencies/integration: uses `plda_pcie_host_init()` with custom `pci_ops` and `sf_host_ops`; depends on `starfive,stg-syscon`, optional PHY/regulator/PERST GPIO, runtime PM, and bulk clocks/resets.
- Hardware-policy details: forces only function 0 to remain enabled, disables LTR forwarding to avoid hangs from uninitialized forwarding address, enables 64-bit prefetchable window support, and treats link-up via syscon `DATA_LINK_ACTIVE`.
- Risks: runtime PM is enabled with `pm_runtime_get_sync()` but its return is ignored; `starfive_pcie_disable_phy()` unconditionally powers off/exits `pcie->phy`, relying on the PHY core to tolerate NULL because parse used `devm_phy_optional_get()`.
- Study notes: this is a good example of how the PLDA core is intended to be extended: platform code owns pre-probe hardware sequencing and event bitmap policy, while the shared core owns PCI/IRQ plumbing.
