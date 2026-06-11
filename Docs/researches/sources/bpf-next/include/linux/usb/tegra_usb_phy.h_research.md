# Research: sources/bpf-next/include/linux/usb/tegra_usb_phy.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/tegra_usb_phy.h`
- Purpose: Tegra-specific USB PHY state/configuration definitions covering SoC quirks, UTMIP tuning, and runtime PHY object state.
- Important symbols: `struct tegra_phy_soc_config`, `struct tegra_utmip_config`, `enum tegra_usb_phy_port_speed`, and `struct tegra_usb_phy`.
- Dependencies/integration: used by Tegra USB PHY/controller code to manage clocks, resets, regulators, PMC regmap access, OTG mode, ULPI linkage, and wake handling.
- Risks/study notes: much of the behavior is encoded as SoC capability booleans rather than generic abstractions; the runtime struct is broad and couples PHY state tightly to Tegra clock/reset/power plumbing.
