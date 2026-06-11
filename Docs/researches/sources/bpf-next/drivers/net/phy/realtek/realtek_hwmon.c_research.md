# Research: sources/bpf-next/drivers/net/phy/realtek/realtek_hwmon.c

Source group: `group-002701-099c40b489b5`
Grouped report: `Docs/researches/groups/group-002701-099c40b489b5_research.md`

## `sources/bpf-next/drivers/net/phy/realtek/realtek_hwmon.c`
- Purpose: hwmon adapter for RTL822x PHY temperature sensing and over-temperature threshold reporting.
- Important symbols: vendor registers `RTL822X_VND2_TSALRM`, `TSSR`, `TSRR`; `rtl822x_hwmon_get_temp()` converts 10-bit signed-ish raw values to millidegrees Celsius; `rtl822x_hwmon_read()` serves `temp_input` and `temp_max`; `rtl822x_hwmon_init()` clears alarm bits and registers the hwmon device.
- Dependencies: hwmon core, phylib MMD access, and the `realtek.h` declaration.
- Integration role: optional monitoring companion to the main Realtek PHY driver, exposing temperature and throttle threshold via standard hwmon APIs.
- Risks: reads do not check for negative MDIO return values before masking/shifting; that could convert read errors into bogus temperatures unless callers guarantee successful accesses elsewhere.
- Study notes: the reported `temp_max` is not just a sensor limit; the comment says the chip drops to 1G when exceeded, so it is a functional thermal throttling threshold.
