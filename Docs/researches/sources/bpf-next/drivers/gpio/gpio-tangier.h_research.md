# Research: sources/bpf-next/drivers/gpio/gpio-tangier.h

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tangier.h`
- Purpose: shared Tangier GPIO header defining the platform data contract used by `gpio-tangier.c` and its users.
- Important symbols/config: `struct tng_wake_regs`, `struct tng_gpio_pinrange`, `GPIO_PINRANGE()`, `struct tng_gpio_pin_info`, `struct tng_gpio_info`, `struct tng_gpio`, wake-register constants for EHL and MRFLD.
- Dependencies/integration: consumed by platform-specific Tangier GPIO drivers that populate register bases, IRQ number, wake register layout, pin ranges, and controller sizing.
- Risks/study notes: this header is effectively the ABI between the generic core and SoC glue; wrong pin-range or wake-register data will miswire GPIO numbering or wake handling.
