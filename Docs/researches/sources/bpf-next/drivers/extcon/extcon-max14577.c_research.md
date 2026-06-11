# Research: sources/bpf-next/drivers/extcon/extcon-max14577.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-max14577.c`
- Purpose: MUIC/extcon driver for MAX14577 and MAX77836 accessories and chargers, with support for jig cables and charger-type specific extcon states.
- Important symbols: `struct max14577_muic_info`, per-chip IRQ tables plus `max14577_parse_irq()` / `max77836_parse_irq()`, `max14577_muic_adc_handler()` and `_chg_handler()`, and hardware path programming via `max14577_muic_set_path()`.
- Integration/deps: parent MAX14577 MFD regmap + regmap IRQ domain, extcon, workqueues, delayed initial detection, and DT/platform-device IDs for both chip variants.
- Risks/study notes: initial accessory detection is deferred by `DELAY_MS_DEFAULT` = 17000 ms, which is unusually long and probably chosen for board bring-up timing. `irq_work` is devm-managed, but `wq_detcable` is plain `INIT_DELAYED_WORK` with no visible remove/cancel path. Accessory coverage is intentionally incomplete; many ADC codes log “isn't used” and return `-EAGAIN`.
