# Research: sources/bpf-next/drivers/net/phy/qcom/qca808x.c

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/qcom/qca808x.c`
- Purpose: driver for QCA8081, including 2.5G advertisement/status handling, fast retrain tuning, master/slave seed control, cable diagnostics, LED control, link stats, and interface selection between SGMII and 2500Base-X.
- Important symbols: `struct qca808x_priv` tracks LED polarity mode and counters; `qca808x_config_init()` programs most silicon workarounds; `qca808x_read_status()` augments generic C45 status with 2.5G LP advertisement and interface selection; `qca808x_config_aneg()` handles the 2.5G AN register; LED helpers and `qca808x_cable_test_get_status()` are reused by other Qualcomm drivers.
- Configuration details: active-high LED polarity is defaulted unless later overridden; possible host interfaces are derived dynamically based on a “1G only” chip-type bit; fast retrain and master/slave seed logic only apply when 2.5G support is present.
- Dependencies: built atop `at803x_*` helpers plus shared `qcom_phy_*` stats helpers; uses C45 PMA/AN registers and vendor MMD/debug space.
- Integration role: provides the common 2.5G Qualcomm PHY implementation and exports reusable cable-test and LED-register helpers consumed by QCA807x and IPQ5018 paths.
- Risks: many configuration writes ignore intermediate errors after the first checked call; “1G only” detection falls back to true on read failure, suppressing 2.5G interfaces conservatively; master/slave seed logic intentionally mutates behavior on link-down, which can complicate reproducibility.
- Study notes: the most important pieces are `qca808x_config_init()`, `qca808x_read_status()`, and the exported helper functions at the end, because they are shared beyond this driver.
