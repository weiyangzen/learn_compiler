# Research: sources/bpf-next/arch/mips/alchemy/common/gpiolib.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/gpiolib.c`
Registers Alchemy GPIO controllers with gpiolib. It provides thin wrappers around SoC-specific GPIO accessors for GPIO1, GPIO2, and the distinct Au1300 GPIO block, then registers the appropriate chip(s) in `alchemy_gpiochip_init()`.

Important symbols are `alchemy_gpio_chip[]`, `au1300_gpiochip`, and the `gpio*_get/set/direction/to_irq` helpers. Dependencies are the Alchemy GPIO backend headers and generic `gpio_chip` APIs. Integration role is exposing board GPIOs to consumers such as the board files above, including named chips like `"alchemy-gpio2"` used by GPIO lookup tables and software nodes. Risks are low; the main thing to study is the fixed global numbering/base scheme because board files depend on it directly.
