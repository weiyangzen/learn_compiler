# Research: sources/bpf-next/drivers/net/phy/aquantia/Makefile

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/aquantia/Makefile`
- Purpose: builds the Aquantia composite module from main, firmware, and LED logic, with hwmon compiled in only when enabled.
- Important wiring: `aquantia-objs` always includes `aquantia_main.o`, `aquantia_firmware.o`, and `aquantia_leds.o`; `aquantia_hwmon.o` is conditional on `CONFIG_HWMON`; `obj-$(CONFIG_AQUANTIA_PHY)` emits `aquantia.o`.
- Integration/risk notes: this layout matches the source split: core driver, firmware loader, LED helper, and optional sensor frontend. HWMON reachability is handled both here and in the header stubs.
