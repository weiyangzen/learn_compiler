# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-plgpio.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-plgpio.c`
- Purpose: GPIO controller plus IRQ handling for SPEAr PLGPIO hardware, integrated with pinctrl GPIO requests.
- Important symbols: `struct plgpio`, `plgpio_direction_input/output`, `plgpio_request/free`, IRQ helpers, `spear310_p2o/o2p`, `plgpio_probe_dt`, `plgpio_suspend/resume`.
- Dependencies: uses `regmap` instead of raw MMIO, optional clock control, GPIO core, irqchip helpers, and `pinctrl_gpio_request/free`.
- Integration role: exposes a GPIO chip for SPEAr platforms where GPIO lines are multiplexed and sometimes irregularly mapped to register bits; can act as an IRQ domain too.
- Special behavior: `p2o/o2p` remapping handles SPEAr310’s sparse/nonlinear bit layout; `p2o_regs` says which register classes need that translation.
- Risks: enable/disable bit semantics are inverted in places and depend entirely on hardware convention; the macro `REG_OFFSET(... sizeof(int *))` bakes register stride assumptions into pointer-size-derived arithmetic.
- More risks: request/free use transformed offsets in some paths and logical offsets in others, so callers must rely on the code’s exact pairing; suspend/resume preserves only listed registers.
- Study notes: IRQ support can be edge-triggered if `eit` exists, otherwise only level-high is accepted; clear-on-read/clear-on-write behavior is encoded by writing `~pending` to `mis`.
