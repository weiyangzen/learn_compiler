# Research: sources/bpf-next/drivers/pinctrl/pinctrl-microchip-sgpio.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-microchip-sgpio.c`
- Purpose: Microchip/Microsemi serial-GPIO controller driver with separate input/output banks, per-pin pinconf level control, GPIO exposure, and optional IRQ support on supported architectures.
- Important symbols/config: `struct sgpio_properties` captures arch-specific register layouts; `sgpio_priv` owns shared controller state; `sgpio_single_shot()` forces immediate output propagation on Ocelot/Sparx5; DT/firmware properties include `microchip,sgpio-port-ranges`, child-bank `ngpios`, and optional IRQ on the input bank.
- Dependencies/integration: uses Ocelot regmap helpers, clock/reset controls, child fwnodes for the two banks, generic pinctrl and gpiochip registration, and chained GPIO IRQ handling for Sparx5-style hardware.
- Risks/study notes: `microchip_sgpio_of_xlate()` uses `>` rather than `>=` on port/bit bounds, so limit values can slip through; `priv->bitcount = ngpios / 32` silently truncates non-multiples; output updates may incur burst-latency and rely on the single-shot workaround.
