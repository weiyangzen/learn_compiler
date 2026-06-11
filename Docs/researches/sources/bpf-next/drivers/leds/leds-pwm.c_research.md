# Research: sources/bpf-next/drivers/leds/leds-pwm.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-pwm.c`
Purpose: generic platform LED driver that maps LED class brightness to PWM duty cycle, with optional `enable` GPIO gating per child fwnode.

Important symbols/configuration: `struct led_pwm_data` holds `led_classdev`, `pwm_device`, cached `pwm_state`, and `active_low`; `led_pwm_set()` scales `brightness` against `cdev.max_brightness`, flips duty for active-low LEDs, keeps the PWM enabled except while suspended, and drives the optional enable GPIO. Child properties used here are `label`, `active-low`, `max-brightness`, `default-state`, `default-brightness`, PWM spec, and optional `enable` GPIO.

Dependencies/integration: relies on firmware child nodes, `devm_fwnode_pwm_get()`, `devm_fwnode_gpiod_get()`, and LED core registration via `devm_led_classdev_register_ext()`. The platform driver binds to OF compatible `pwm-leds`.

Risks/study notes: `max-brightness` is read into zeroed storage with no local fallback, so absent/invalid configuration can propagate a bad `max_brightness` into duty scaling. `LEDS_DEFSTATE_KEEP` reconstructs brightness from current PWM state, so startup behavior depends on hardware/bootloader state being readable.
