# Research: sources/bpf-next/drivers/net/phy/qcom/qca807x.c

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/qcom/qca807x.c`
- Purpose: driver for Qualcomm QCA8072/QCA8075 multi-port/package PHYs, including combo copper/fiber operation, package-level PQSGMII/PSGMII/QSGMII setup, LEDs, GPIO repurposing, and shared stats.
- Important symbols: `struct qca807x_shared_priv` stores package-wide mode/drive strength; `struct qca807x_priv` stores DAC tuning and counters; `qca807x_phy_package_probe_once()` and `_config_init_once()` perform package-global configuration; `qca807x_configure_serdes()` toggles combo port between TP and fiber; LED APIs are split into parse/set/get/reset helpers.
- Configuration details: DT supports `qcom,tx-drive-strength-milliwatt`, `qcom,package-mode`, several DAC flags, and optional `gpio-controller`. Combo ports expose fiber capability by setting `phydev->max_n_ports = 2` and FIBRE linkmode bits.
- Dependencies: depends on `PHY_PACKAGE`, `phy_port`, shared Qualcomm helpers (`at803x_*`, `qca808x_*`, `qcom_phy_*`), gpiolib, and phylib package accessors such as `__phy_package_read*`.
- Integration role: one driver instance participates in package-wide programming, per-port status, optional LED offload, optional GPIO controller registration, and media-side SerDes reconfiguration for SFP/combo use.
- Risks: package-once init is critical and failures can invalidate all member PHYs; combo/fiber behavior depends on chip-configuration register semantics; LED hardware-control status helpers use inverted logic (`status` means force disabled), so callers must read carefully; `qca807x_probe()` tests `phy_read(...CHIP_CONFIGURATION)` as a boolean, not a masked mode value.
- Study notes: understand package-global init before per-port callbacks. The combo port path (`attach_mii_port`, `configure_serdes`, fiber read-status logic) is the main nontrivial integration surface.
