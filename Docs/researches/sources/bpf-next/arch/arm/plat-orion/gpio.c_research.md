# Research: sources/bpf-next/arch/arm/plat-orion/gpio.c

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/gpio.c`
Purpose: Orion GPIO controller driver plus chained IRQ handling and Orion-specific LED blink support.

Important symbols/configuration: `struct orion_gpio_chip`; register offset helpers; gpiolib ops (`orion_gpio_request`, `direction_input/output`, `get`, `set`, `to_irq`); platform APIs `orion_gpio_set_unused`, `orion_gpio_set_valid`, `orion_gpio_set_blink`, `orion_gpio_led_blink_set`; IRQ handlers `gpio_irq_set_type`, `gpio_irq_handler`, `orion_gpio_init`.

Dependencies: gpiolib, IRQ domain/generic-chip APIs, raw MMIO accessors, LED consumer API, debugfs, and local header `plat/orion-gpio.h`.

Integration role: exposes GPIO lines to gpiolib and maps per-pin interrupts onto a secondary IRQ space. `mpp.c` uses `orion_gpio_set_valid()` to mark which muxed pins may be used as GPIOs.

Risks: only two chips are supported via static `orion_gpio_chips[2]`. `orion_gpio_set_unused()` writes registers without locking during init, assuming safe early boot context. Both-edge IRQ emulation flips polarity in software and explicitly documents a race. `gpiochip_add_data()` return value is ignored, so failed registration would leave partial setup.

Study notes: the IRQ model is worth studying carefully: edge and level interrupts share the same top-level cause path but are split into two generic-chip types with different mask/ack registers.
