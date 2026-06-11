# Research: sources/bpf-next/drivers/thermal/khadas_mcu_fan.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/khadas_mcu_fan.c`
Simple cooling-device driver that maps thermal cooling states `0..3` to Khadas MCU fan levels through regmap writes. Key pieces are `khadas_mcu_fan_set_level()`, the `thermal_cooling_device_ops`, and PM/shutdown handlers that force the fan off then restore the cached level; the main risk is state drift because the driver never reads the hardware’s initial level and trusts its local cache.
