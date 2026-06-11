# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6318.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6318.c`
- **Purpose:** BCM6318 pinctrl/pinmux front-end built on the shared BCM63xx helper layer.
- **Important symbols/config:** `BCM6318_MODE_REG`, `BCM6318_MUX_REG`, `BCM6318_PAD_REG`; `struct bcm6318_function` carries `mode_val` and `mux_val`; `bcm6318_rmw_mux()` and `bcm6318_set_pad()` perform register updates through regmap.
- **Dependencies/integration:** Relies on `pinctrl-bcm63xx.h` and `bcm63xx_pinctrl_probe()` for descriptor setup and GPIO registration; DT pin maps come from `pinconf_generic_dt_node_to_map_pin`.
- **Behavior notes:** Each GPIO is its own group; functions are mostly LED/network-related overlays. `gpio_request_enable()` explicitly restores GPIO mode for pins 0-12 and 13-41 with different mux defaults, and clears pad config for the latter range.
- **Risks:** Only pins below 42 are explicitly reset in `gpio_request_enable()`, so upper pins rely on having no special mux state in this file. Naming reuse of `BCM6328_*_MASK` macros in a BCM6318 file is harmless but easy to misread.
- **Study notes:** Good example of the BCM63xx pattern: small SoC-specific tables plus a couple of register helpers, with the common GPIO plumbing delegated elsewhere.
