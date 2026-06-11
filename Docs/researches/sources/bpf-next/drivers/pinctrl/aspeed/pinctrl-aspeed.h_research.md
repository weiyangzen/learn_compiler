# Research: sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed.h

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/aspeed/pinctrl-aspeed.h`
- Shared Aspeed pinctrl interface/header. It defines the pinconf descriptor types used by SoC-specific drivers and declares the common helper APIs implemented in `pinctrl-aspeed.c`.
- `struct aspeed_pin_config` maps a generic pinconf parameter to a pin range, SCU register offset, and bitmask. `struct aspeed_pin_config_map` separately maps pinconf arguments to encoded register values. `struct aspeed_pinctrl_data` aggregates pins, pinconf tables, the mux engine state, and the SCU regmap.
- Key helper macros are `ASPEED_PINCTRL_PIN()` for populating `struct pinctrl_pin_desc`, `ASPEED_SB_PINCONF()` for simple single-bit pinconf definitions, and the convenience pairs `ASPEED_PULL_DOWN_PINCONF()` / `ASPEED_PULL_UP_PINCONF()` that auto-generate both the enable and disable entries.
- Dependencies are the kernel pinctrl/pinmux/pinconf headers, `regmap`, and the lower-level mux-expression definitions in `pinmux-aspeed.h`.
- Integration role: SoC files like `pinctrl-aspeed-g6.c` instantiate arrays of pins/configs/confmaps using these types and macros, then pass an initialized `struct aspeed_pinctrl_data` into `aspeed_pinctrl_probe()`.
- Risks and study notes: the config model is intentionally split between “where are the bits?” and “what do values mean?”, which keeps SoC tables compact but makes debugging require both arrays. The header itself contains no bounds or validation logic; all correctness depends on the tables built by SoC-specific code.
