# Research: sources/bpf-next/drivers/phy/amlogic/phy-meson-gxl-usb2.c

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/amlogic/phy-meson-gxl-usb2.c`
- Purpose: USB2 PHY driver for GXL/GXM that manages reset, optional clock, host/device pulldown configuration, and simple power/reset sequencing.
- Important symbols: `phy_meson_gxl_usb2_set_mode()` directly toggles `DM_PULLDOWN`, `DP_PULLDOWN`, and `ID_PULLUP` in `U2P_R0`; `phy_meson_gxl_usb2_power_on()` clears `POWER_ON_RESET` then reapplies the cached mode.
- Dependencies: regmap MMIO, optional `"phy"` clock, optional shared `"phy"` reset, generic PHY API. Compatible is `"amlogic,meson-gxl-usb2-phy"`.
- Integration role: standalone USB2 PHY; starts in host mode at probe and exposes `set_mode`, `reset`, power, init/exit hooks.
- Risks: `mode` defaults to host and is reused on power-on even if consumer never called `set_mode`. No validation of clock presence beyond optional API. Power/reset logic depends on `is_enabled` rather than hardware readback.
- Study notes: compared with G12A, this is a lightweight pad-control driver; the important behavior is how USB host vs device maps to pull-up/pull-down bits.
