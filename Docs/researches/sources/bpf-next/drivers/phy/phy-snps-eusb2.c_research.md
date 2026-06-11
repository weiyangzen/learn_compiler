# Research: sources/bpf-next/drivers/phy/phy-snps-eusb2.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-snps-eusb2.c`
- Purpose: SoC-specific Synopsys eUSB2 HS PHY driver shared between Qualcomm SM8550 and Samsung Exynos2200, with optional chaining to a repeater PHY.
- Important symbols: `struct snps_eusb2_hsphy`, per-SoC `snps_eusb2_phy_drvdata`, ref-clock tables, register-write helper `snps_eusb2_hsphy_write_mask()`, SoC init routines `exynos_snps_eusb2_hsphy_init()` / `qcom_snps_eusb2_hsphy_init()`, and the top-level `snps_eusb2_hsphy_init()/exit()/set_mode()`.
- Dependencies/integration: depends on bulk clocks, regulators, optional reset control, generic PHY core, DT match data, and an optional nested PHY obtained through `devm_of_phy_optional_get()` for repeater coordination.
- Risks/study notes: bring-up is almost entirely fixed register programming with minimal hardware-status verification. Probe requires one clock named `"ref"`; missing that name is fatal. Mode changes are forwarded to the repeater, so the combined topology matters.
