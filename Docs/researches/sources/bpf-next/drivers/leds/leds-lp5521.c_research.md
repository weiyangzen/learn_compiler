# Research: sources/bpf-next/drivers/leds/leds-lp5521.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lp5521.c`
Purpose: LP5521 programmable LED-engine driver layered on the shared `lp55xx` framework. Important symbols are chip-specific register constants, `lp5521_post_init_device()` for reset/config/clock/current setup, `lp5521_run_engine()` with timing waits for mode transitions, and a self-test checking external clock status/current register sanity. Dependencies are the common `leds-lp55xx-common.h` framework, platform data (`charge_pump_mode`, clock mode), firmware loading hooks, and LED engine sysfs attributes. Integration role: supplies LP5521-specific ops/config to the generic LP55xx core; risks are reliance on precise mandatory delays and on undocumented dummy-read behavior during reset validation.
