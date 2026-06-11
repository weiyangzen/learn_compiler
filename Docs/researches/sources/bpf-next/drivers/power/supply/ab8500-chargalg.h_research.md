# Research: sources/bpf-next/drivers/power/supply/ab8500-chargalg.h

Source group: `group-003100-dde77b98c11f`
Grouped report: `Docs/researches/groups/group-003100-dde77b98c11f_research.md`

## `sources/bpf-next/drivers/power/supply/ab8500-chargalg.h`
- Purpose: lightweight interface between the AB8500 charging algorithm and underlying charger implementations.
- Important symbols: `struct ux500_charger_ops` with `enable`, `check_enable`, `kick_wd`, and `update_curr`; `struct ux500_charger` bundling a power-supply handle, capability limits, watchdog refresh, and enabled state; `psy_to_ux500_charger()` helper reads `drv_data`.
- Dependencies/configuration: built on top of the power-supply core; valid only for PSUs of type `POWER_SUPPLY_TYPE_MAINS` or `POWER_SUPPLY_TYPE_USB` whose `drv_data` is a `struct ux500_charger`.
- Integration role: `ab8500_chargalg.c` discovers AC/USB charger backends through the PSU graph and then drives them through this ops table instead of hard-coding register access.
- Risks: the contract is implicit and type-based; if a PSU advertises the right type but different `drv_data`, the cast helper becomes unsafe.
- Study notes: this header defines the abstraction boundary that lets the charging FSM stay backend-agnostic.
