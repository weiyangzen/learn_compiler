# Research: sources/bpf-next/drivers/gpio/gpio-xlp.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-xlp.c`
- Purpose: Broadcom/Netlogic XLP GPIO driver with bitmap-based handling for up to 96 pins and chained IRQ support.
- Important symbols/config: per-feature registers are repeated every 32 pins; helpers compute register set via `(gpio / 32) * 4`; interrupt type/polarity are programmed separately through `gpio_intr_type` and `gpio_intr_pol`.
- Dependencies: platform MMIO, spinlock, gpio_irq_chip chained handler, ACPI matching.
- Integration role: probe maps resources, caches register base pointers, installs a 70-line gpiochip, configures IRQ chip and parent chained handler, then calls `gpiochip_add_data()`.
- Risks/study notes: `direction_output()` only enables output mode and does not write the requested `state`; `.base = 0` asks for a fixed global GPIO base; chained IRQ handler walks only currently enabled bits, which reduces scan cost but depends on accurate `gpio_enabled_mask` bookkeeping.
