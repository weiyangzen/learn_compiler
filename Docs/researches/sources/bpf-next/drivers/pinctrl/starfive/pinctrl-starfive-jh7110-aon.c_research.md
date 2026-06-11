# Research: sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110-aon.c

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/starfive/pinctrl-starfive-jh7110-aon.c`
- Thin SoC/controller descriptor for the JH7110 always-on pinctrl/GPIO block. It delegates almost all mechanics to the shared JH7110 core.
- Provides:
  - `jh7110_aon_pins[]` pin list for AON pads.
  - Controller register offsets and masks for GPIO, IRQ, and padcfg placement.
  - `jh7110_aon_set_one_pin_mux()` to apply GPIO muxing only for low-numbered GPIO pins when `func == 0`.
  - `jh7110_aon_get_padcfg_base()` returning the base only for pads below `PAD_GMAC0_MDC`.
  - AON-specific chained IRQ handler and hardware interrupt init.
- `jh7110_aon_pinctrl_info` is the main integration contract passed through OF match data to `jh7110_pinctrl_probe()`.
- Integration role: instantiates the generic JH7110 engine for the AON register map, with `pm_sleep_ptr(&jh7110_pinctrl_pm_ops)`.
- Risks: padcfg availability is range-limited; pins at/after `PAD_GMAC0_MDC` effectively have no padconf path in this visible code. Also, GPIO functionality is only meaningful for the first `ngpio` pins.
- Study notes: compare with `...-sys.c` to see how different controllers supply different `set_one_pin_mux`, padcfg ranges, and IRQ register layouts while reusing the same core.
