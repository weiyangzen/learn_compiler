# Research: sources/bpf-next/drivers/net/phy/realtek/realtek_main.c

Source group: `group-002702-ad9400fa6121`
Grouped report: `Docs/researches/groups/group-002702-ad9400fa6121_research.md`

## `sources/bpf-next/drivers/net/phy/realtek/realtek_main.c`
Purpose: main Linux phylib driver for many Realtek PHY families, from 10/100 parts through 2.5G/5G/10G-capable devices and SFP-mode/internal variants.
Important symbols/config: large register map of paged/vendor MMD registers; `struct rtl821x_priv` stores DT-driven options like `realtek,aldps-enable`, `realtek,clkout-disable`, SSC toggles, clock handle, and saved interrupt mask; core helpers include `rtl821x_*page()`, interrupt ack/config handlers, RGMII delay setup, WoL, LED HW control, SerDes/inband/rate-matching setup, cable-test logic for RTL8224, and PHY matching helpers for ambiguous IDs.
Dependencies/integration: tightly coupled to phylib/genphy, MDIO Clause 22/45 access, ethtool cable-test/WoL/LED APIs, OF/device properties, `pm_wakeirq`, optional `CONFIG_REALTEK_PHY_HWMON`, and `module_phy_driver(realtek_drvs)` registration. The driver table is the integration hub that maps per-chip behavior into phylib callbacks.
Risks/study notes: heavy use of undocumented “magic” page/register writes means behavior is vendor-knowledge dependent; page save/restore discipline is critical; several paths bridge C22 and vendor MMD space for RTL822x and are easy to misread; `rtlgen_write_mmd()` visibly passes arguments to `rtlgen_write_vend2()` in the `MDIO_AN_EEE_ADV` case in a suspicious order, worth auditing; WoL/config helper paths also contain some unchecked low-level writes.
