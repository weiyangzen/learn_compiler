# Research: sources/bpf-next/drivers/regulator/da9121-regulator.c

Source group: `group-003124-1c3f57c9e987`
Grouped report: `Docs/researches/groups/group-003124-1c3f57c9e987_research.md`

## `sources/bpf-next/drivers/regulator/da9121-regulator.c`
- Purpose: I2C regulator driver for multiple Dialog buck-converter families (`DA9121/22/30/31/32/9217/9220/9141/9142`) with variant-specific current ranges, modes, descriptors, and IRQ/event handling.
- Important symbols: `struct da9121` is the device state; `variant_parameters[]` maps logical variant to buck count/phase/current range; `local_da9121_regulators[][]` picks regulator descriptors per variant; `status_event_handling[]` defines IRQ-to-notifier behavior.
- Configuration: subtype comes from OF match data, then `da9121_assign_chip_model()` maps it to `variant_id` plus 1-channel or 2-channel `regmap_config`; optional DT properties include `dlg,no-gpio-control`, `dlg,irq-polling-delay-passive-ms`, per-buck `enable-gpios`, and `dlg,ripple-cancel`.
- Dependencies: I2C/regmap/regulator core, DT bindings header `dlg,da9121-regulator.h`, regulator platform data `linux/regulator/da9121.h`, GPIO consumer API, threaded IRQs, and delayed workqueue polling.
- Integration role: probe allocates chip state, validates device/variant IDs from OTP registers, masks IRQs, registers per-buck regulators, then optionally enables IRQ-based event handling with persistent-event masking plus delayed polling until status clears.
- Risks/study notes: `da9121_of_parse_cb()` appears to set ripple-cancel only when `of_property_read_u32()` fails its truth test, so visible logic looks inverted relative to usual kernel style; `da9121_irq_handler()` always notifies on `chip->rdev[DA9121_IDX_BUCK1]`, even for BUCK2-specific events; `da9121_i2c_probe()` does not visibly call `i2c_set_clientdata()`, but `remove()` expects it.
