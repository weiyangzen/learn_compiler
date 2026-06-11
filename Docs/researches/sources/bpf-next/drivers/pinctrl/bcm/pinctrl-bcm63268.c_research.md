# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm63268.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm63268.c`
- **Purpose:** BCM63268 pinctrl/pinmux driver with multiple control planes: LED, MODE, CTRL, and BASEMODE.
- **Important symbols/config:** `struct bcm63268_function` selects one of `BCM63268_LEDCTRL`, `MODE`, `CTRL`, or `BASEMODE`; some pins store basemode constraints in `pinctrl_pin_desc.drv_data`; `bcm63268_set_gpio()` clears conflicting modes before muxing.
- **Dependencies/integration:** Uses the shared BCM63xx regmap-based framework; DT mapping is generic per-pin pinconf.
- **Behavior notes:** The driver models both single-pin muxes and multi-pin groups (`nand_grp`, `dectpd_grp`, `vdsl_phy*_grp`). `bcm63268_pinctrl_set_mux()` first forces all pins in the chosen group back to GPIO-safe defaults, then asserts exactly one control register path for the requested function.
- **Risks:** The function group names for `vdsl_phy_override_[0-3]` reference `vdsl_phy_override_*_grp`, but the defined groups are `vdsl_phy[0-3]_grp`; that is a visible name mismatch that would break those function/group links.
- **Study notes:** This file shows a more complex BCM63xx mux model where “GPIO restore” must clear several orthogonal control registers before enabling the target function.
