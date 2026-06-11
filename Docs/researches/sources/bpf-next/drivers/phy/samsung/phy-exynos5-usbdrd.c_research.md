# Research: sources/bpf-next/drivers/phy/samsung/phy-exynos5-usbdrd.c

Source group: `group-002988-0b575684d6ef`
Grouped report: `Docs/researches/groups/group-002988-0b575684d6ef_research.md`

## `sources/bpf-next/drivers/phy/samsung/phy-exynos5-usbdrd.c`
- Purpose: large multi-SoC Samsung USB DRD PHY driver spanning Exynos5, Exynos7870/850/990, Exynos2200, GS101, and ExynosAutoV920 variants.
- Important symbols: `struct exynos5_usbdrd_phy`, `struct exynos5_usbdrd_phy_drvdata`, per-SoC `phy_cfg_*` tables, `exynos5_usbdrd_phy_probe()`, multiple `phy_ops` sets, CR-port helpers, Type-C orientation support, and tune tables (`exynos7870_tunes`, `gs101_tunes`, etc.).
- Configuration/register model: combines MMIO regions (`phy`, optional `pcs`, optional `pma`), PMU isolation bits, bulk clocks, bulk regulators, and many SoC-specific init/power/tuning sequences; reference clock selection is derived from the `ref` core clock.
- Dependencies: generic PHY, bulk clock/regulator APIs, syscon/regmap, Type-C switch, optional secondary PHY lookup (`hs_phy`), DT `reg-names`/`phy-names`/`orientation-switch`.
- Integration role: this is the main USB3/DRD PHY frontend for many Samsung SoCs, creating one or two PHY handles (`UTMI`, `PIPE3`) and dispatching all bring-up details through drvdata hooks and tuning tables.
- Risks: code paths differ substantially by SoC and by PHY role; probe always creates `EXYNOS5_DRDPHYS_NUM` PHY objects even when the matched `phy_cfg` array visibly contains one entry, so correctness depends on how consumers index them; many sequences use fixed delays and magic register values with little runtime validation.
- Study notes: GS101 and ExynosAutoV920 paths are effectively separate sub-drivers living in the same file; the Type-C orientation callback also mutates UTMI VBUS-valid forcing, not just lane orientation.
