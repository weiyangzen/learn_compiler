# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi.c

Source group: `group-003065-3c3ffc6a1039`
Grouped report: `Docs/researches/groups/group-003065-3c3ffc6a1039_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi.c`
- Purpose: core Allwinner sunXi pinctrl/gpio/irq driver implementation. It translates DT pin state nodes into pinctrl maps, programs mux/pull/drive registers, exposes GPIO operations, manages per-bank regulators, and creates a linear IRQ domain over banked PIO interrupt hardware.
- Important symbols/configuration: register address helpers (`sunxi_mux_reg`, `sunxi_data_reg`, `sunxi_dlevel_reg`, `sunxi_pull_reg`, `sunxi_bank_offset`), DT parsers (`sunxi_pctrl_parse_*`, `sunxi_pctrl_dt_node_to_map`), pinconf ops (`sunxi_pconf_*`), mux/gpio ops (`sunxi_pmx_*`, `sunxi_pinctrl_gpio_*`), IRQ chip/domain plumbing (`sunxi_pinctrl_irq_*`), debounce setup, and the top-level probe helper `sunxi_pinctrl_init_with_flags()`. Flags switch register layout, bank count, and power-mode register offset.
- Dependencies: Linux pinctrl/gpio/irqdomain/chained-irq/regulator/clk/device-tree APIs; `dt-bindings/pinctrl/sun4i-a10.h`; private layout/descriptor data from `pinctrl-sunxi.h`.
- Integration role: generic engine shared by SoC-specific sunXi descriptor tables. `sunxi_pinctrl_init_with_flags()` is the main entrypoint used by platform drivers to register pinctrl, gpiochip, and IRQ handling for a described controller.
- Risks: DT mapping code logs unsupported pins/functions and continues, so bad DT can degrade into partial configuration instead of failing hard. `sunxi_pmx_request()` error path calls `regulator_put(s_reg->regulator)` before assigning `s_reg->regulator`, which looks like a resource-handling bug. Register writes are mostly spinlock-protected, but some bias/debounce writes are not uniformly serialized.
- Study notes: the driver assumes one pin per pinctrl group; function/group state is synthesized at probe time from per-pin descriptors plus variant masks. GPIO IRQ mode is implemented by remuxing pins between GPIO input and IRQ function, with special handling for SoCs where IRQ reads require temporary mux changes.
