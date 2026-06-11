# Research: sources/bpf-next/drivers/gpio/gpio-reg.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-reg.c`
- Purpose: helper/core code for a simple single-register GPIO block with fixed per-line direction and optional IRQ-number translation.
- Important symbols/config: `struct gpio_reg`, fixed `direction` bitmap (`1 = input`), cached `out` register image, `gpio_reg_init()`, `gpio_reg_resume()`, optional `irqs[]` plus `irq_domain`.
- Dependencies/integration: exported helper API from `<linux/gpio/gpio-reg.h>`, can be devm-managed or standalone, uses direct MMIO `readl_relaxed()/writel_relaxed()`.
- Risks: only fixed-direction designs are supported; output values are treated as write-only and cached; `set_multiple()` and masks assume a single `unsigned long` worth of GPIOs.
- Study notes: input `get()` double-reads because some hardware latches on first read; `to_irq()` maps either Linux IRQs directly or HW IRQs through a supplied domain.
