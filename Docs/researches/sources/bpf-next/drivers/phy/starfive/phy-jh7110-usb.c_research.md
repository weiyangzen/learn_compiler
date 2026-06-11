# Research: sources/bpf-next/drivers/phy/starfive/phy-jh7110-usb.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/starfive/phy-jh7110-usb.c`
- Purpose: JH7110 USB2 PHY driver handling clocking, low-speed keepalive, and syscon split-connect control.
- Important symbols: `usb2_phy_set_mode()` accepts host/device/OTG, toggles LS keepalive except in device mode, and sets `USB_PDRSTN_SPLIT` in sys syscon; `.init` sets the 125 MHz clock rate, enables `app_125m`, and forces RX normal power.
- Dependencies/config: clocks `"125m"` and `"app_125m"`, MMIO base, syscon by compatible `"starfive,jh7110-sys-syscon"`.
- Integration role: USB2 PHY provider for Cadence USB on JH7110.
- Risks/study notes: no explicit power-off/reset logic beyond disabling `app_125m`. Syscon is looked up after provider registration object creation but before probe returns, so failure aborts the whole driver.
