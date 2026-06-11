# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-37xx.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-37xx.c`
- Standalone Armada 37xx driver implementing pinctrl, GPIO, GPIO IRQs, and suspend/resume handling for two pin blocks (`GPIO1` north bridge and `GPIO2` south bridge).
- Important runtime structures are `armada_37xx_pin_group` (supports split ranges and up to three mux values/functions), `armada_37xx_pmx_func`, and `armada_37xx_pm_state`; the driver synthesizes function/group relationships at probe time with `armada_37xx_fill_group()` and `armada_37xx_fill_func()`.
- Integration role is broader than other mvebu files: resource 0 is a regmap for mux/GPIO registers, resource 1 is raw MMIO for IRQ registers, GPIO child fwnode is discovered dynamically, and the driver registers a chained IRQ chip plus NOIRQ suspend/resume hooks that restore mux state and re-sync both-edge IRQ polarity. Risks: pinconf group ops are stubs returning `-ENOTSUPP`, and function allocation assumes unique function count will not exceed pin count.
