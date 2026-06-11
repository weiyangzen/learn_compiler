# Research: sources/bpf-next/drivers/leds/leds-gpio-register.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-gpio-register.c`
Purpose: small helper for creating a `leds-gpio` platform device from static platform data while duplicating the LED array into heap memory. Key symbol is `gpio_led_register_device()`, which copies `gpio_led_platform_data` and its `leds[]`, then calls `platform_device_register_resndata()`. Dependencies are the platform bus and `kmemdup`. Integration role: init-time convenience API for board code; risk is narrow scope and legacy nature, with only minimal validation (`num_leds` must be nonzero).
