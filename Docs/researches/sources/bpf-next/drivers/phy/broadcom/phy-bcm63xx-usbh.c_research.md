# Research: sources/bpf-next/drivers/phy/broadcom/phy-bcm63xx-usbh.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-bcm63xx-usbh.c`
- Purpose: variant-heavy USB host/device PHY controller for BCM63xx, normalizing different register maps and power/setup quirks under one generic PHY.
- Important symbols: `bcm63xx_usbh_phy_variant` defines per-SoC register offsets plus which bits to set/clear for power, setup, swap control, test port, and device mode. `bcm63xx_usbh_phy_xlate()` stores `device_mode` from the phandle argument before using simple xlate.
- Dependencies: optional clocks `"usbh"`/`"usb_ref"`, exclusive reset, generic PHY API, multiple compatible-specific variant tables.
- Integration role: consumer selects host/device via phandle arg; init enables clocks, resets, configures endian swap, setup bits, USB sim/test-port values, and optional device-mode UTMI bits; power_on/off only manipulate PLL control bits when present.
- Risks: several macros around `USBH_PLLC_CLKSEL_MASK` look suspiciously defined from the mask instead of the shift, but that field is not used in visible code. Many SoC behaviors are magic or inferred from vendor BSP values. `device_mode` is mutable global state on the provider.
- Study notes: this file is best read as a compatibility table plus a generic init engine; per-SoC differences live almost entirely in `variant`.
