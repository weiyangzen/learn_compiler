# Research: sources/bpf-next/drivers/irqchip/irq-meson-gpio.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-meson-gpio.c`
- Purpose: Amlogic Meson GPIO interrupt multiplexer, routing many GPIO hwirqs onto a limited number of GIC interrupt channels.
- Important symbols: `struct meson_gpio_irq_params`, per-SoC parameter tables, channel allocator `meson_gpio_irq_request_channel()/release_channel()`, register programming helpers, `meson_gpio_irq_domain_alloc/free()`.
- Dependencies/integration: hierarchical over GIC SPI domain, OF-only, with SoC-specific mux and trigger programming supplied through `irq_ctl_ops`.
- Risks: channel scarcity is fundamental; allocation order determines channel assignment; both-edge support is SoC-specific and sometimes routed through nonintuitive register layouts (`edge_both_offset`, alternate regs).
- Study notes: key mental model is “GPIO pin -> scarce channel -> parent GIC SPI”; stored chip data is a pointer into `channel_irqs[]`, which doubles as both channel identity and parent hwirq source.
