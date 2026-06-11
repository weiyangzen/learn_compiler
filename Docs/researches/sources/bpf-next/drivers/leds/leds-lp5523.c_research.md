# Research: sources/bpf-next/drivers/leds/leds-lp5523.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lp5523.c`
Purpose: LP5523/LP55231 programmable 9-channel LED-engine driver using the shared LP55xx core plus extra self-test and engine-mux support. Key logic is `lp5523_post_init_device()`, `lp5523_init_program_engine()` which seeds muxing programs into each engine, `lp5523_run_engine()`, and `lp5523_selftest()` that uses ADC-based LED diagnostics. Dependencies are LP55xx common helpers, OF/I2C match data, platform LED/current definitions, and custom sysfs attributes for engine state/master faders. Integration role: higher-capability engine driver with runtime pattern firmware and mux control; risks include large amounts of register scripting, timing-sensitive engine status checks, and self-test depending on pdata channel ordering/current settings.
