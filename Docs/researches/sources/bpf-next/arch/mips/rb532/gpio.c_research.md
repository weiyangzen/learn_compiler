# Research: sources/bpf-next/arch/mips/rb532/gpio.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/rb532/gpio.c`
- Purpose: GPIO controller driver for the RB532/RC32434 GPIO block, plus a few exported helpers for IRQ/pinmux configuration.
- Key symbols: `struct rb532_gpio_chip`, `rb532_set_bit()`, `rb532_gpio_get/set/direction_*()`, `rb532_gpio_to_irq()`, exported `rb532_gpio_set_ilevel()`, `rb532_gpio_set_istat()`, `rb532_gpio_set_func()`, `rb532_gpio_init()`.
- Dependencies/integration: direct-register driver built on `gpio_chip`, ioremaps the fixed GPIO region, and maps GPIO IRQs into the platform’s interrupt numbering scheme with `8 + 4 * 32 + gpio`.
- Risks/study notes: `gpiochip_add_data()` return status is ignored. Register updates serialize with `local_irq_save()` rather than a shared lock, which is simple but worth checking against SMP/RT assumptions.
