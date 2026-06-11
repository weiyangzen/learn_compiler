# Research: sources/bpf-next/drivers/phy/lantiq/phy-lantiq-vrx200-pcie.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/lantiq/phy-lantiq-vrx200-pcie.c`
- Purpose: PCIe PHY driver for Lantiq VRX200/ARX300, configuring PLL/analog settings, enabling clocks, handling resets, and applying vendor workarounds after PLL lock.
- Important symbols/configuration: `struct ltq_vrx200_pcie_phy_priv`, `ltq_vrx200_pcie_phy_common_setup()`, `pcie_phy_36mhz_mode_setup()`, `ltq_vrx200_pcie_phy_wait_for_pll()`, `ltq_vrx200_pcie_phy_apply_workarounds()`, `ltq_vrx200_pcie_phy_xlate()`. Only `LANTIQ_PCIE_PHY_MODE_36MHZ` is implemented.
- Dependencies/integration: Uses one MMIO range exposed via 8-bit/16-bit `regmap`, an RCU syscon phandle, two clocks (`pdi`, `phy`), separate PHY/PCIe resets, and DT properties describing the RCU endian register location/mask.
- Risks/study notes: Mode support is intentionally incomplete; all SSC/25/100 MHz variants return `-EINVAL`. Post-lock workaround writes are highly vendor-specific and repeated in loops, so they are likely silicon errata handling rather than tunable policy.
