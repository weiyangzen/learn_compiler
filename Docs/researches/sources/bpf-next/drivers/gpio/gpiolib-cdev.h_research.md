# Research: sources/bpf-next/drivers/gpio/gpiolib-cdev.h

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-cdev.h`
Purpose: internal header exposing GPIO chardev registration hooks.

Important symbols/configuration:
- `gpiolib_cdev_register(struct gpio_chip *gc, dev_t devt)`
- `gpiolib_cdev_unregister(struct gpio_device *gdev)`

Dependencies/integration:
- Called from broader gpiolib chip/device registration code.
- Keeps chardev implementation isolated from the rest of the subsystem.

Risks:
- Very small surface, but signature split (`gpio_chip` in register, `gpio_device` in unregister) requires callers to track which object phase they are in.

Study notes:
- Useful only as an entry-point map into `gpiolib-cdev.c`.
