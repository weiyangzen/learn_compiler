# Research: sources/bpf-next/drivers/phy/nuvoton/phy-ma35d1-usb2.c

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/nuvoton/phy-ma35d1-usb2.c`
Simple USB2 PHY power-control driver for MA35D1 using a syscon register and a clock.

Important symbols:
- `MA35_SYS_REG_USBPMISCR` and bit definitions `PHY0POR`, `PHY0SUSPEND`, `PHY0COMN`, `PHY0DEVCKSTB`.
- `struct ma35_usb_phy`: clock, device pointer, syscon regmap.
- `ma35_usb_phy_power_on()`: enables clock, checks whether PHY is already operational, otherwise resets and polls for the UTMI 60 MHz clock stable bit.
- `ma35_usb_phy_power_off()`: clock disable only.
- `ma35_usb_phy_probe()`: resolves `"nuvoton,sys"` syscon phandle, gets the first clock, creates/registers a generic PHY.

Dependencies:
- syscon-backed regmap via DT phandle.
- one clock from DT.
- generic PHY framework.

Integration role:
- Provides a very small generic PHY used by MA35 USB controller consumers.
- Hardware state is managed through one shared miscellaneous control register rather than per-PHY MMIO space.

Risks:
- `regmap_read()`/`regmap_update_bits()` return values are mostly ignored except for the poll path.
- `power_off()` only disables the clock; it does not explicitly re-suspend or power down the PHY bits.
- Poll timeout is short (`10`/`1000` in `regmap_read_poll_timeout`), so clock bring-up assumptions are strict.

Study notes: this is a good contrast with larger PHY drivers: probe is straightforward, and nearly all behavior lives in the single `power_on()` sequence.
