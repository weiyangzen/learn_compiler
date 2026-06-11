# Research: sources/bpf-next/drivers/power/supply/Makefile

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/Makefile`
- Purpose: maps `CONFIG_*` symbols to the power-supply core objects and individual driver objects/modules.
- Important symbols/configuration: `subdir-ccflags-$(CONFIG_POWER_SUPPLY_DEBUG) := -DDEBUG`; `obj-$(CONFIG_BATTERY_88PM860X) += 88pm860x_battery.o`; `obj-$(CONFIG_CHARGER_88PM860X) += 88pm860x_charger.o`; `obj-$(CONFIG_AB8500_BM) += ab8500_bmdata.o ab8500_charger.o ab8500_fg.o ab8500_btemp.o ab8500_chargalg.o`.
- Dependencies/integration: mirrors the Kconfig selections and shows the AB8500 stack is a multi-object built-in/module bundle, whereas the 88PM860x battery and charger are separate objects.
- Risks: build composition matters for symbol visibility: AB8500 headers export globals/prototypes used across those objects, so partial selection is impossible by design. `-DDEBUG` changes logging behavior across the whole subdir, not per-driver.
- Study notes: useful for module naming and linkage expectations; the file also shows that the TH1520 pwrseq driver is outside this `drivers/power/supply` build unit.
