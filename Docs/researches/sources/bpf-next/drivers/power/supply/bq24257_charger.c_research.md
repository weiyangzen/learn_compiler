# Research: sources/bpf-next/drivers/power/supply/bq24257_charger.c

Source group: `group-003103-35ed372b273f`
Grouped report: `Docs/researches/groups/group-003103-35ed372b273f_research.md`

## `sources/bpf-next/drivers/power/supply/bq24257_charger.c`
- Purpose: regmap-based charger driver for bq24250/bq24251/bq24257 exposing one USB charger power-supply with a small sysfs extension and optional automatic input-current-limit selection using the chip’s D+/D- charger detection.
- Important symbols/config: `enum bq24257_fields` + `bq24257_reg_fields[]` define a per-bitfield regmap-field API; lookup tables convert firmware/current/voltage values to register indices; `struct bq24257_init_data` stores initial encoded settings; firmware properties are required `ti,charge-current`, `ti,battery-regulation-voltage`, `ti,termination-current`, optional `ti,current-limit`, `ti,ovp-voltage`, `ti,in-dpm-voltage`. Missing `ti,current-limit` enables autoset.
- Dependencies: regmap/regmap-field, GPIO descriptor for optional `pg`, threaded IRQ, delayed work, power-supply class, OF/ACPI match data.
- Integration role: probe resets the chip, programs static charging parameters, optionally enables D+/D- based limit detection, tracks `(status,fault,power_good)` in `struct bq24257_state`, and pushes changes to userspace through `power_supply_changed()` when IRQs indicate input/battery state transitions.
- Risks: `INPUT_CURRENT_LIMIT` getter rejects hardware-only “external ILIM” / “production & test” codes with `-ENODATA`; BQ24250 lacks PG pin and autoset support, so behavior diverges by chip; autoset can race with user writes, mitigated by cancelling delayed work in `bq24257_set_input_current_limit()`.
- Study notes: the state machine is simple but important: `bq24257_get_chip_state()` feeds `bq24257_handle_state_change()`, which drives DPDM re-detection and input-limit restoration on cable removal/insertion. Sysfs only exposes OVP, DPM threshold, HZ mode, and SYSOFF.
