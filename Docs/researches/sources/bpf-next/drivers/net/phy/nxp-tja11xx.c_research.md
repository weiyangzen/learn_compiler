# Research: sources/bpf-next/drivers/net/phy/nxp-tja11xx.c

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/nxp-tja11xx.c`
- Purpose: Driver for earlier NXP TJA1100/TJA1101/TJA1102/TJA1102S BroadR-Reach / 100BASE-T1 PHYs, including dual-port TJA1102 quirks, hwmon alarms, cable test, and interrupt support.
- Important symbols/config:
  - `struct tja11xx_priv` holds the `phydev`, a deferred work item used to register TJA1102 port 1, and RMII flags.
  - Register model is Clause 22/vendor-specific (`MII_ECTRL`, `MII_CFG1`, `MII_INTSRC`, `MII_COMMCFG`, etc.).
  - DT property `nxp,rmii-refclk-in` influences RMII interface mode.
- Dependencies:
  - Uses generic phylib plus `hwmon`, `ethtool` cable-test netlink helpers, OF MDIO helpers, and kernel workqueues.
- Integration role:
  - `tja11xx_config_init()` enables register writes, fixes interface mode, wake/power state, sleep timeout, auto-op, and ACKs interrupts.
  - `tja11xx_config_aneg()` only adjusts master/slave selection and optionally runs a cable test before `__genphy_config_aneg()`.
  - TJA1102 port 0 schedules `tja1102_p1_register()` to synthesize/register port 1 as a second PHY device on the adjacent MDIO address.
  - hwmon exposes two alarms via `MII_INTSRC`: temperature and undervoltage.
- Risks:
  - Dual-port TJA1102 registration is deferred work that assumes port 1 is always `addr + 1`; the code explicitly says anything beyond two ports would need rework.
  - Alarm attribute naming in `tja11xx_hwmon_read()` is easy to mix up: `hwmon_in_lcrit_alarm` maps to `TEMP_ERR`, while `hwmon_temp_crit_alarm` maps to `UV_ERR`.
  - Cable-test support is polling-based and only active on certain variants.
- Study notes:
  - The TJA1102 port-splitting logic is the main nontrivial part; read `tja1102_p0_probe()`, `tja1102_p1_register()`, and `tja1102_match_phy_device()` together.
  - Compared with the newer C45 driver, this file is much more Clause 22/vendor-register oriented.
