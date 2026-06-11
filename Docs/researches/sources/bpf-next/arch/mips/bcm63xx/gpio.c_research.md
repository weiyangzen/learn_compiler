# Research: sources/bpf-next/arch/mips/bcm63xx/gpio.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/gpio.c`
Purpose: GPIO chip implementation for BCM63xx with MMIO-backed get/set/direction operations. Important symbols: `bcm63xx_gpio_chip`, cached output shadows `gpio_out_low/high`, `bcm63xx_gpio_init()`. Dependencies: CPU-specific low-output register choice, spinlock, gpiolib. Integration: registered in `bcm63xx_register_devices()` before board devices that request GPIOs. Risks/study notes: `.get` reads output data registers, so this is mainly an output-state view; behavior on true input sampling depends on hardware register semantics not shown here.
