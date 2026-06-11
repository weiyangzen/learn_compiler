# Research: sources/bpf-next/drivers/misc/apds9802als.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/apds9802als.c`
Purpose: simple I2C/sysfs ambient light sensor driver for APDS9802.
Important symbols: `als_lux0_input_data_show()` triggers a one-shot measurement and returns raw 16-bit lux data; `als_sensing_range_show/store()` manage range via register `0x81`; runtime PM hooks toggle power through register `0x80`.
Dependencies: I2C SMBus helpers, sysfs, mutexes, runtime PM.
Integration role: standalone misc sensor driver exposing a small custom sysfs group under `apds9802als`.
Risks: probe calls `als_set_default_config()` before `mutex_init(&data->mutex)`; several SMBus writes have ignored return values inside measurement path; sysfs API uses deprecated permission macros.
Study notes: data-ready polling checks register `0x86` bit `0x80`; range values map to “4095” or “65535” user-visible maxima, not direct register values.
