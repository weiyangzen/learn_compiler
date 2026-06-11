# Research: sources/bpf-next/drivers/power/supply/bq25890_charger.c

Source group: `group-003104-a096db48d8bb`
Grouped report: `Docs/researches/groups/group-003104-a096db48d8bb_research.md`

## `sources/bpf-next/drivers/power/supply/bq25890_charger.c`
- Purpose: I2C/regmap charger driver for TI `BQ25890/BQ25892/BQ25895/BQ25896`, exposing a USB power-supply, optional OTG/VSYS regulators, IRQ-driven state updates, and optional Pump Express voltage boosting.
- Important symbols/config: `enum bq25890_fields` plus `bq25890_reg_fields[]` define bitfield access; `bq25890_tables[]` converts engineering units to register indices; `struct bq25890_device` carries regmap fields, cached state, USB notifier/work, Pump Express work, and firmware-derived init data.
- Configuration surface: DT/firmware properties include required `ti,*` charging limits and optional `linux,secondary-charger-name`, `linux,pump-express-vbus-max`, `linux,iinlim-percentage`, `linux,skip-reset`, `linux,read-back-settings`, `ti,use-ilim-pin`, `ti,boost-low-freq`.
- Dependencies/integration: Linux `power_supply`, `regmap_field`, `regulator`, `usb_phy`, GPIO IRQ, OF/ACPI matching; integrates with a secondary charger power-supply by forcing it into Hi-Z during OTG/Pump Express sequences.
- Risks/study notes: one field map serves multiple chip revisions, so reserved/variant-only bits are handled by convention rather than per-variant masking; `bq25890_tspct_tbl[]` contains a suspicious `-10` entry between `-90` and `-120`; ADC conversion polling in `bq25890_update_state()` ignores poll errors; some property logic reads `bq->state` after copying a local snapshot, so minor lockless staleness is possible.
