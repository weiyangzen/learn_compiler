# Research: sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzt2h.c

Source group: `group-003056-3f4be8516d00`
Grouped report: `Docs/researches/groups/group-003056-3f4be8516d00_research.md`

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzt2h.c`
- **Purpose:** Newer Renesas RZ/T2H-family pinctrl/GPIO driver, structurally similar to `pinctrl-rzg2l.c` but simplified around fixed per-port bitmaps and a different register map.
- **Important symbols/configuration:** Register macros (`P/PM/PMC/PFC/DRCTL/RSELP`) define two-region access; `RZT2H_GET_BASE()` selects normal vs safety register space. `rzt2h_drive_strength_ua[]` is the electrical table. `rzt2h_gpio_irq_map[]` hardcodes GPIO-to-parent IRQ routing.
- **Dependencies/integration:** Integrates generic pinctrl/pinmux/pinconf, GPIO hierarchical IRQs, DT `pinmux`, and named MMIO resources `"nsr"` and optional `"srs"`. The optional `"srs"` region enables “safety ports” and programs `RSELP`.
- **Integration role:** Provides mux, pinconf, GPIO, and optional interrupt-controller behavior for `r9a09g077` and `r9a09g087`, with SoC differences expressed only as per-port availability bitmaps in `struct rzt2h_pinctrl_data`.
- **Risks:** IRQ freeing looks suspicious in the visible code: `rzt2h_gpio_irq_domain_free()` indexes `used_irqs` with `hwirq - RZT2H_INTERRUPTS_START`, but `hwirq` is the GPIO line, while allocation uses the parent IRQ number. That mismatch can clear the wrong bitmap bit. Safety-port availability depends on presence of the optional `"srs"` resource, so DTS/resource mistakes can make valid pins reject as `-EINVAL`.
- **Study notes:** Compare this file against `pinctrl-rzg2l.c`: the DT mapping and generic pinctrl glue are similar, but electrical config is concentrated in one 64-bit `DRCTL` register per port and mux selection is simpler.
