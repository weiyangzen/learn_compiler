# Research: sources/bpf-next/arch/sh/boards/mach-x3proto/gpio.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-x3proto/gpio.c`
Purpose: baseboard GPIO input and GPIO-to-IRQ bridge for SH-X3 prototype hardware using key-controller registers. Important symbols: `x3proto_gpio_chip` with input-only semantics, `x3proto_irq_domain`, `x3proto_gpio_irq_handler()` demuxing `KEYDETR` bits into domain IRQs, and `x3proto_gpio_setup()` enabling an interrupt line through `ilsel_enable(ILSEL_KEY)`, registering the chip/domain, and attaching a chained handler. Dependencies/integration: relies on the baseboard interrupt-selector API (`ilsel_*`), generic GPIO and IRQ-domain frameworks, and raw key-controller MMIO regs. Risks/study: GPIOs are implemented as interrupt-capable key-detect lines, not general-purpose bidirectional pins; init rollback paths are present but lightly checked.
