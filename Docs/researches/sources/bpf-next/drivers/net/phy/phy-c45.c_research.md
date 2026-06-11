# Research: sources/bpf-next/drivers/net/phy/phy-c45.c

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/phy-c45.c`
- Purpose: Core generic Clause 45 phylib implementation: abilities discovery, autonegotiation, forced-mode PMA setup, link reading, EEE, BASE-T1, OATC14 cable/PLCA/SQI helpers, loopback, fast retrain.
- Important symbols/config:
  - `genphy_c45_baset1_able()` caches `phydev->pma_extable` and steers many BASE-T1-specific paths.
  - `genphy_c45_pma_setup_forced()`, `genphy_c45_an_config_aneg()`, `genphy_c45_read_status()` are the central generic entry points drivers reuse.
  - OATC14 helpers add standard management support for 10BASE-T1S cable test, SQI/SQI+, and PLCA in MMD 31.
- Dependencies:
  - Includes `mdio-open-alliance.h` and `phylib-internal.h`.
  - Consumed by many vendor drivers in this manifest (`mxl-gpy`, `ncn26000`, `nxp-c45-tja11xx`).
- Integration role:
  - Provides exported helper symbols that vendor drivers plug directly into `struct phy_driver`.
  - Bridges ethtool link modes, Clause 45 standard registers, and phylib `phy_device` fields.
- Risks:
  - Behavior forks significantly for BASE-T1 vs classic copper PHYs; callers need to understand which path their device triggers.
  - Some helpers treat optional registers leniently (`genphy_c45_read_eee_abilities()` ignores unsupported-register errors); debugging missing EEE support requires remembering that.
  - `genphy_c45_pma_setup_forced()` assumes PMA/PMD type from requested speed and current abilities; unusual PHY media combinations may need vendor overrides.
- Study notes:
  - Best reading path: capabilities discovery, AN config/restart, status read, then optional blocks (EEE, OATC14, PLCA).
  - This file is the shared behavioral substrate that explains why many vendor drivers are small.
