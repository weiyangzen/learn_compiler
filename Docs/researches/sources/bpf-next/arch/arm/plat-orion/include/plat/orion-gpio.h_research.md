# Research: sources/bpf-next/arch/arm/plat-orion/include/plat/orion-gpio.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/include/plat/orion-gpio.h`
Purpose: public Orion GPIO extensions beyond standard gpiolib.

Important symbols/configuration: `orion_gpio_set_unused`, `orion_gpio_set_blink`, `orion_gpio_led_blink_set`, `orion_gpio_set_valid`; capability flags `GPIO_INPUT_OK` and `GPIO_OUTPUT_OK`; init entry `orion_gpio_init()`.

Dependencies: gpiod descriptor API, IRQ domains, init/MMIO types.

Integration role: gives board/platform code a way to declare mux-valid GPIOs and invoke hardware blink support that generic gpiolib does not model directly.

Risks: `orion_gpio_init()` takes a fixed `int irq[4]` fan-in topology; callers must map GPIO groups correctly or interrupt routing will be wrong.

Study notes: `set_valid` is foundational: MPP code uses it to prevent clients from requesting pins configured for alternate functions.
