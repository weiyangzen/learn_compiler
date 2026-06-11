# Research: sources/bpf-next/drivers/power/supply/Kconfig

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/Kconfig`
- Purpose: Kconfig menu for the power-supply subsystem and individual battery/charger drivers.
- Important symbols/configuration: `POWER_SUPPLY` enables the subsystem; `POWER_SUPPLY_DEBUG` drives `-DDEBUG`; `POWER_SUPPLY_HWMON` enables hwmon export; the relevant local options are `BATTERY_88PM860X`, `CHARGER_88PM860X`, `AB8500_BM`, plus many other driver toggles.
- Dependencies: entries encode subsystem requirements such as `MFD_88PM860X`, `MFD_AB8500`-style support, I2C, IIO, OF, regulators, and extcon.
- Integration role: this file is the build-time entry point that determines whether the 88PM860x and AB8500 objects in the companion `Makefile` are compiled and linked.
- Risks: `CHARGER_88PM860X` explicitly depends on `BATTERY_88PM860X`, so the charger cannot be built without the battery monitor. `AB8500_BM` is `bool`, not `tristate`, so its multi-object stack is either built-in or absent.
- Study notes: for this subset, the fastest trace is `Kconfig symbol -> Makefile object -> driver file`.
