# Research: sources/bpf-next/drivers/regulator/rt6190-regulator.c

Source group: `group-003131-79f524567970`
Grouped report: `Docs/researches/groups/group-003131-79f524567970_research.md`

## `sources/bpf-next/drivers/regulator/rt6190-regulator.c`
- Purpose: high-voltage Richtek regulator driver with voltage/current-limit control, runtime PM, cached alert handling, and IRQ-based fault notification.
- Important symbols/configuration: output voltage/current are 16-bit little-endian raw fields handled by custom `regmap_raw_{read,write}` helpers in ops; `rt6190_out_enable()` preserves 4 bytes of output configuration across an enable transition because hardware resets them when coming out of off state. `rt6190_regulator_desc` is static and exposes voltage, current limit, discharge, and mode.
- Dependencies/integration: optional `"enable"` GPIO, regmap with flat cache, runtime PM hooks that physically gate the chip, and IRQ handler that latches alert bits into `cached_alert_evt` for later `get_error_flags()`.
- Risks: enable/disable paths are tightly coupled to runtime PM and cached alert semantics; failures in the middle of `enable()` could leave PM and hardware state mismatched. The output voltage range is very large, so selector interpretation must exactly match device encoding.
- Study notes: `rt6190_init_registers()` hard-codes ADC, ratio, alert mask, and OCP defaults before registration.
