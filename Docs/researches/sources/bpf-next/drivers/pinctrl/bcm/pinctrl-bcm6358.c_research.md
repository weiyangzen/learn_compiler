# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6358.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6358.c`
- **Purpose:** BCM6358 pinctrl/pinmux driver for overlay-style mode bits, with explicit GPIO-direction changes when switching some functions on.
- **Important symbols/config:** `BCM6358_MODE_REG` bit definitions; `struct bcm6358_pingroup` adds `mode_val` and desired direction mask; `struct bcm6358_priv` wraps a `regmap_field` over overlay bits 0-15.
- **Dependencies/integration:** Built atop the BCM63xx helper; uses `pinctrl_find_gpio_range_from_pin()` to locate the GPIO chip and drive directions after muxing.
- **Behavior notes:** Groups are multi-pin functional bundles (`uart1_grp`, `utopia_grp`, etc.). `gpio_request_enable()` disables all functions for a pin by clearing any overlay bits listed in that pin’s `drv_data`.
- **Risks:** `bcm6358_pinctrl_set_mux()` uses `bcm6358_pins[pin]` inside loops over `pg->grp.npins` instead of indexing by `pg->grp.pins[pin]`; the same mistake appears in the direction-setting loop. Function group names also visibly mismatch defined group names for at least `spi_cs_2_3` and `clkrst`.
- **Study notes:** This file is useful precisely because it differs from the simpler BCM63xx drivers: overlay arbitration and GPIO direction side effects are first-class.
