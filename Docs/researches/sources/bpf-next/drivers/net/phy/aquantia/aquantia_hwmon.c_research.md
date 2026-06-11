# Research: sources/bpf-next/drivers/net/phy/aquantia/aquantia_hwmon.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/aquantia/aquantia_hwmon.c`
- Purpose: optional hwmon frontend exposing PHY temperature, thresholds, and alarm bits through Linux hwmon.
- Important symbols: `aqr_hwmon_get()/set()` translate the PHY’s signed fixed-point 1/256 C format to millidegrees; `aqr_hwmon_read()/write()` map hwmon attributes onto thermal provision/status registers.
- Dependencies/integration: compiled only when `CONFIG_HWMON` is reachable; `aqr_hwmon_probe()` sanitizes the MDIO device name into an alphanumeric hwmon name and registers the device with standard hwmon ops.
- Risks/study notes: temperature input is gated by `VEND1_THERMAL_STAT2_VALID`, returning `-EBUSY` until the reading is valid. The channel model is intentionally small: one temperature channel plus threshold/alarm controls.
