# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6328.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm6328.c`
- **Purpose:** BCM6328 pinctrl/pinmux driver over the shared BCM63xx helper.
- **Important symbols/config:** `BCM6328_MODE_REG`, `BCM6328_MUX_{LO,HI,OTHER}_REG`; synthetic pins `36` (`hsspi_cs1`) and `38` (`usb_p2`) exist only for mux routing; `bcm6328_rmw_mux()` updates mode and 2-bit mux fields.
- **Dependencies/integration:** Uses regmap via `bcm63xx_pinctrl_probe()`; generic DT pin mapping; strict pinmux mode enabled.
- **Behavior notes:** Normal GPIOs 0-31 are single-pin groups, plus two non-GPIO mux-only groups. `gpio_request_enable()` resets a pin by writing mode `0` and mux `0`.
- **Risks:** Pins 36 and 38 are outside the GPIO count and only meaningful as mux endpoints; that distinction matters if tracing userspace-visible GPIO numbering versus pinctrl numbering.
- **Study notes:** This is the simplest BCM63xx variant in the subset and a good baseline for understanding the family’s “mode bit + 2-bit mux selector” layout.
