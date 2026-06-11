# Research: sources/bpf-next/drivers/power/supply/axp288_fuel_gauge.c

Source group: `group-003102-7b587416f1f9`
Grouped report: `Docs/researches/groups/group-003102-7b587416f1f9_research.md`

## `sources/bpf-next/drivers/power/supply/axp288_fuel_gauge.c`
- Purpose: AXP288 battery fuel-gauge driver exposing capacity, voltage, OCV, current, charge counters, and low-capacity alert threshold on x86 platforms.
- Important symbols/configuration: `struct axp288_fg_info` caches register-derived measurements and IIO raw readings; `no_current_sense_res` module parameter removes current/coulomb-counter properties and changes the capacity source to OCV-capacity registers.
- Dependencies: ACPI quirk helpers, DMI no-battery blacklist, IOSF MBI access serialization, parent `axp20x_dev` regmap/regmap-IRQ, globally named IIO channels (`axp288-chrg-curr`, `axp288-chrg-d-curr`, `axp288-batt-volt`), and power-supply core.
- Integration role: `probe()` rejects systems where AXP288 battery support should not be active, acquires IIO channels manually (not device-mapped), reads initial firmware-programmed gauge settings, registers the battery power supply, and attaches threaded IRQs that just invalidate caches and notify userspace.
- Risks/study notes: cached values refresh at most once per minute unless invalidated; `pwr_op` is only loaded during initial register read and later `PRESENT` answers reuse that cached field; the static `fuel_gauge_desc.num_properties` is mutated when `no_current_sense_res` is set, which is worth remembering if studying multi-instance behavior.
