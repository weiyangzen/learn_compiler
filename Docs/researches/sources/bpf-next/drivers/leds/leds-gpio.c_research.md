# Research: sources/bpf-next/drivers/leds/leds-gpio.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-gpio.c`
Purpose: generic GPIO LED driver supporting DT/fwnode children, platform data, blinking hooks, retain-state flags, and shutdown semantics. Core pieces are `create_gpio_led()`, DT path `gpio_leds_create()`, legacy/platform-data path `gpio_led_probe()`, and `gpio_led_set()`/`gpio_blink_set()` bridging LED core operations to GPIO or platform blink callbacks. Dependencies include gpiod APIs, optional pinctrl default state selection, LED init helpers, and legacy GPIO-number fallback. Integration role: the main LED wrapper for on/off GPIO outputs; risks are mixed legacy/modern configuration paths, silent skipping of unavailable platform LEDs, and behavior differences between sleepable and non-sleepable GPIOs.
