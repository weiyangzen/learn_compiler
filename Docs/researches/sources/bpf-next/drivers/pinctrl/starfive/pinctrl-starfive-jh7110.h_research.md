# Research: sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110.h

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110.h`
- Shared header for the JH7110 StarFive family core.
- Defines runtime state `struct jh7110_pinctrl`, IRQ register descriptor `struct jh7110_gpio_irq_reg`, and the controller descriptor `struct jh7110_pinctrl_soc_info`.
- `jh7110_pinctrl_soc_info` is the main polymorphic interface: pin list, GPIO register layout/masks, optional padcfg lookup, controller-specific mux callback, IRQ handler, and IRQ hardware-init hook.
- Exported symbols connect common and per-controller objects: `jh7110_set_gpiomux()`, `jh7110_pinctrl_probe()`, `jh7110_from_irq_desc()`, and `jh7110_pinctrl_pm_ops`.
- Integration role: this is the contract between `pinctrl-starfive-jh7110.c` and the SYS/AON wrapper files.
- Risk/study note: several members are optional callback hooks; core behavior depends heavily on whether a controller fills them in.
