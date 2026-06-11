# Research: sources/bpf-next/drivers/gpio/gpio-brcmstb.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-brcmstb.c`
Broadcom STB UPG GPIO driver with banked MMIO GPIO plus optional interrupt-controller support. Core state is `brcmstb_gpio_priv`/`brcmstb_gpio_bank`; probe parses `brcm,gpio-bank-widths`, builds one `gpio_generic_chip` per non-empty bank, creates a linear `irq_domain`, and wires a chained parent IRQ and PM callbacks for wake/quiesce/restore. Dependencies are gpiolib generic helpers, OF properties, irqdomain/chained IRQ APIs, and PM wake APIs; study the empty-bank numbering and width handling because real banks expose `ngpio=32` while `bank->width` may be smaller, so invalid offsets mostly degrade to warnings.
