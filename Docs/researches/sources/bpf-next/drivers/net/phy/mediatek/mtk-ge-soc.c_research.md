# Research: sources/bpf-next/drivers/net/phy/mediatek/mtk-ge-soc.c

Source group: `group-002695-f903ce3afc91`
Grouped report: `Docs/researches/groups/group-002695-f903ce3afc91_research.md`

## `sources/bpf-next/drivers/net/phy/mediatek/mtk-ge-soc.c`
- Purpose: driver for MediaTek/Airoha SoC gigabit PHYs (`MT7981`, `MT7988`, `AN7581`, `AN7583`) with extensive analog/EEE finetuning, efuse-driven calibration, package-shared LED polarity handling, and shared LED helper integration.
- Important symbols/config: many vendor register and token-ring field definitions, calibration enums (`CAL_ITEM`, `CAL_MODE`), shared/package structs (`mtk_socphy_shared`, `mtk_socphy_priv` via `mtk.h`), calibration helpers (`cal_cycle`, `rext_*`, `tx_*`, `start_cal`, `mt798x_phy_calibration`), finetune functions (`mt7981_phy_finetune`, `mt7988_phy_finetune`, `mt798x_phy_common_finetune`, `mt798x_phy_eee`), and per-model probe/config callbacks.
- Dependencies: nvmem for `phy-cal-data`, regmap/syscon and OF phandle lookup for MT7988 bootstraps, phylib package support (`devm_phy_package_join`, `phy_package_probe_once`, `phy_package_get_priv`), MediaTek helper APIs from `mtk.h`, and pinctrl for LED pin muxing.
- Integration role: `config_init()` applies per-chip analog/EEE tuning and calibration. `probe()` variants either allocate per-PHY private state or join a package for MT7988, read shared bootstrap polarity info, initialize LED state, and sometimes recalibrate immediately. `an7583_config_init()` just powers the PHY up because `BMCR_PDOWN` defaults on.
- Risks: calibration logic mixes efuse-derived values and software binary-search calibration with many magic constants and tight timing assumptions; breakage here is likely electrical/link-quality, not immediate compile-time failure. MT7988 LED polarity depends on shared package bootstrap bits and MDIO address-to-port mapping.
- Study notes: read this file in layers: shared calibration engine, per-chip finetune tables, EEE tuning, then probe/package/LED plumbing. The package-sharing path for MT7988 is the main structural difference from simpler PHY drivers.
