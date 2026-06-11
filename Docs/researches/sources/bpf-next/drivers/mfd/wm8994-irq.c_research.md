# Research: sources/bpf-next/drivers/mfd/wm8994-irq.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/mfd/wm8994-irq.c`
- Purpose: IRQ-domain and regmap-IRQ glue for WM8994-family chips, exposing codec/GPIO interrupt sources to child devices.
- Important symbols: `wm8994_irqs[]` maps logical IRQ indices to status/mask bits; `wm8994_irq_chip` describes the two-register interrupt controller; `wm8994_irq_init()/wm8994_irq_exit()` are exported entry points used by the core driver. The edge-trigger shim uses `wm8994_edge_irq()`, `wm8994_edge_irq_map()`, and `wm8994_edge_irq_ops`.
- Dependencies/configuration: depends on `regmap_add_irq_chip`, IRQ domains, GPIO APIs, and platform data fields `irq_flags` and `irq_gpio`. Default top-level flags are `IRQF_TRIGGER_HIGH | IRQF_ONESHOT`, but edge-triggered systems are special-cased through a synthetic one-IRQ domain.
- Integration role: `wm8994_irq_init()` decides whether the parent IRQ can be used directly or must be translated through a GPIO edge handler; after registration it unmasks the top-level interrupt controller with `WM8994_INTERRUPT_CONTROL = 0`.
- Risks: `WM8994_IRQ_GPIO(9)` uses `WM8994_GP8_EINT`, which looks like a likely table typo. In the edge-trigger path, `regmap_add_irq_chip()` is registered on the mapped synthetic IRQ, but `wm8994_irq_exit()` always calls `regmap_del_irq_chip(wm8994->irq, ...)`; cleanup may not match setup. The edge IRQ domain created by `irq_domain_create_linear()` is not torn down here. `wm8994_edge_irq()` spins while the GPIO reads asserted, so a stuck-high line could loop indefinitely.
- Study notes: there are two interrupt layers in the edge-trigger case: a GPIO-backed threaded parent handler repeatedly dispatches one nested virq, and the regmap IRQ core then fans that out to per-source nested interrupts for children.
