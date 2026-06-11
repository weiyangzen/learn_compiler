# Research: sources/bpf-next/drivers/leds/leds-lp5562.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lp5562.c`
Purpose: LP5562 programmable RGBW LED-engine driver built on LP55xx common infrastructure, plus predefined pattern execution and engine mux switching between RGB and white. Important symbols are `lp5562_post_init_device()`, `lp5562_run_engine()`, `lp5562_multicolor_brightness()`, and predefined-pattern support via `lp5562_run_predef_led_pattern()`/`lp5562_store_pattern()`. Dependencies are the LP55xx common core, OF/I2C match data, optional predefined patterns in platform data, and sysfs attributes for pattern selection and engine mux. Integration role: supplies LP5562-specific register layout and behavior to the common framework while adding white-channel routing policy; risks are strong coupling to pdata-provided patterns, manual program-memory writes, and hardware timing requirements around opmode/enable transitions.
