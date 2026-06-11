# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm63xx.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm63xx.c`
- **Purpose:** Shared BCM63xx infrastructure that registers the SoC-specific pinctrl instance and any child GPIO controllers.
- **Important symbols/config:** `bcm63xx_reg_mask_xlate()` maps logical GPIO offsets to the unusual banked register layout; GPIO register bases are `BCM63XX_DIROUT_REG` and `BCM63XX_DATA_REG`.
- **Dependencies/integration:** Uses `gpio-regmap`, `syscon_node_to_regmap()`, OF child iteration, and the per-SoC `struct bcm63xx_pinctrl_soc` callbacks from `pinctrl-bcm63xx.h`.
- **Behavior notes:** Probe builds a `pinctrl_desc` from SoC tables, registers pinctrl, then scans the parent node’s children for compatible GPIO subnodes and registers a gpio-regmap instance for each.
- **Risks:** The helper assumes the pinctrl device sits under a syscon parent and that GPIO children are also nested under that parent; all BCM63xx variants in this subset depend on that DT topology.
- **Study notes:** This file is the main integration hub for the BCM63xx subfamily; most per-SoC files are thin data/register wrappers around it.
