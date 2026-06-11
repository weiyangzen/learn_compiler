# Research: sources/bpf-next/drivers/acpi/sbs.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/sbs.c`
- Purpose: Smart Battery System driver built on the ACPI SMBus host controller, exporting batteries and charger presence through the power-supply framework.
- Important symbols/configuration: module param `cache_time`; core state is `struct acpi_sbs` plus per-slot `struct acpi_battery`; read tables `info_readers[]` and `state_readers[]` define SMBus command-to-field mapping; probe/remove flow is `acpi_sbs_probe()` / `acpi_sbs_remove()`.
- Dependencies: ACPI SMBus HC helpers from `sbshc.h`, power_supply core, platform driver model, and an Apple-machine quirk to skip manager probing.
- Integration role: translates SBS manager/battery/charger SMBus registers into generic battery and AC adapter power-supply devices.
- Risks: cached state can be stale for up to `cache_time`; managerless mode effectively assumes only battery slot 0 is meaningful; callback-driven updates mainly notify on presence/AC changes, not every quantitative state change.
- Study notes: units are scaled from SBS spec fields using battery mode/spec bits; charger presence is inferred from charger status word bit checks, with explicit handling for known bogus `0xffff` implementations.
