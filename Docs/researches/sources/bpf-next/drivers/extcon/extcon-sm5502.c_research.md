# Research: sources/bpf-next/drivers/extcon/extcon-sm5502.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-sm5502.c`
Purpose: Silicon Mitus SM5502/SM5504/SM5703 MUIC extcon driver family with per-chip IRQ tables/register init tables and a shared attach/detach-to-extcon mapping path.

Important symbols/configuration:
- `struct sm5502_type` parameterizes chip differences: IRQ table, regmap IRQ chip, init register list, OTG device-type marker, and chip-specific IRQ parser.
- `sm5502_reg_data[]` vs `sm5504_reg_data[]` show different bring-up programming.
- `sm5502_muic_get_cable_type()` decodes ADC plus `DEV_TYPE1` to distinguish USB SDP, dedicated charger, OTG, and overloaded open/ground values.
- `sm5502_muic_cable_handler()` maps only a narrow set of recognized types to extcon states and manual switch/VBUS routing.
- `sm5502_parse_irq()` and `sm5504_parse_irq()` convert virqs into `irq_attach` / `irq_detach` flags; most other interrupts are acknowledged but ignored.

Dependencies/integration:
- Uses local header `extcon-sm5502.h` for register layout and switch encodings.
- Uses devm regmap IRQ chip setup and per-virq threaded handlers.
- Exposes USB, USB host, and USB charger SDP/DCP extcon states.

Risks:
- `prev_cable_type` in `sm5502_muic_cable_handler()` is static function-local, so detach history is shared globally across instances.
- The code handles only a subset of enumerated accessory types; many ADC codes simply return 0 with debug logging, so extcon coverage is intentionally incomplete.
- `sm5502_init_dev_type()` writes initialization registers by inverting some values in a non-obvious way; correctness depends on datasheet semantics of mask registers.
- Probe is misspelled `sm5022_muic_i2c_probe`, which is harmless but easy to grep past.

Study notes:
- The main architectural idea is “generic family driver + chip descriptor.” Compare `sm5502_data` and `sm5504_data` to see how new variants are slotted in.
- Cold-plug detection is delayed after probe, then `sm5502_init_dev_type()` programs defaults; ordering mirrors other MUIC drivers in this directory.
