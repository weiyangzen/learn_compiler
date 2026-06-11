# Research: sources/bpf-next/drivers/power/supply/mt6370-charger.c

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/mt6370-charger.c`
- Purpose: MT6370 charger/OTG driver with a more structured `regmap_field` abstraction, BC1.2 attach state machine, and MIVR/CFO recovery logic using ADC readings.
- Important symbols: `enum mt6370_chg_reg_field`, `mt6370_chg_fields[]`, and `mt6370_chg_field_get/set()` centralize bitfield access; `struct mt6370_priv` stores `iio` ADCs, workqueue objects, IRQ numbers, and current USB type.
- Configuration and dependencies: depends on parent `regmap`, all IIO ADC channels via `devm_iio_channel_get_all()`, named IRQs `attach_i`, `uvp_d_evt`, `mivr`, optional OTG enable GPIO via `of_parse_cb`, and ordered workqueue execution.
- Integration role: registers a USB power-supply, OTG regulator, IRQ handlers, and background work items; `POWER_SUPPLY_PROP_ONLINE` is used internally to drive attach/detach flow and BC1.2 sequencing.
- Behavior: `bc12_work` enables charger detection or translates detected USB status into `POWER_SUPPLY_USB_TYPE_*`; `mivr_dwork` reads IBUS and toggles `CFO_EN` if MIVR hit occurs at very low bus current.
- Risks and study notes: `F_VMIVR` setter intentionally rounds upward with `linear_range_get_selector_high()` and saturates on error, so requested limits may not round the same way other properties do; attach/BC1.2 flow is stateful and split across IRQs plus workqueue, so ordering bugs are plausible.
