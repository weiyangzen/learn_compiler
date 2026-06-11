# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a33.c

Source group: `group-003064-fbaa433001e8`
Grouped report: `Docs/researches/groups/group-003064-fbaa433001e8_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun8i-a33.c`
Purpose: A33-specific derivative of the A23 layout with some audio/UART differences and a nontrivial IRQ-bank remap. Key config is `sun8i_a33_pins[]`, `sun8i_a33_pinctrl_irq_bank_map[] = { 1, 2 }`, and `sun8i_a33_pinctrl_data` (`irq_banks = 2`, `disable_strict_mode = true`), which tells the generic core that only later banks participate in external interrupts. Integration remains a single-compatible `sunxi_pinctrl_init()` driver. Risk/study point: the explicit IRQ bank map means bank numbering in pin definitions is not identical to IRQ controller bank numbering.
