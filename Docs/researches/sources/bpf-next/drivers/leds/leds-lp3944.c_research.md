# Research: sources/bpf-next/drivers/leds/leds-lp3944.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lp3944.c`
Purpose: driver for the LP3944 “Funlight” chip supporting 8 LEDs with on/off and one shared hardware blink pattern via DIM0. Important symbols are `lp3944_led_set()`, `lp3944_dim_set_period()`, `lp3944_dim_set_dutycycle()`, and platform-data-driven `lp3944_configure()`. Dependencies are I2C SMBus byte data, platform data describing LED type/name/default status, and a mutex protecting shared selector registers. Integration role: converts Linux brightness/blink calls into selector-register state and DIM registers; risks are platform-data-only configuration, only one hardware blink profile for all blinking LEDs, and partial use of LP3944 capabilities.
