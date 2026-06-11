# Research: sources/bpf-next/drivers/phy/marvell/phy-berlin-usb.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-berlin-usb.c`
- Purpose: single-port Berlin USB PHY driver that resets the block and writes a fixed PLL/TX/RX/analog tuning sequence on `power_on`.
- Important symbols: `phy_berlin_pll_dividers[]` selects SoC-specific divider words from match data; `phy_berlin_usb_priv` stores base/reset/divider; only `power_on` is implemented.
- Dependencies/integration: generic PHY core, reset framework, MMIO resource, OF match data via `device_get_match_data()`, simple provider translation.
- Risks: no power-off or lock/calibration polling, so success only means registers were written; repeated writes to `USB_PHY_TX_CTRL0` are opaque magic sequencing; reset return value is ignored.
- Study notes: `"marvell,berlin2-usb-phy"` and `"marvell,berlin2cd-usb-phy"` differ only in PLL divider programming.
