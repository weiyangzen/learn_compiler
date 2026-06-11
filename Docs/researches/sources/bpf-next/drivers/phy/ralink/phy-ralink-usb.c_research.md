# Research: sources/bpf-next/drivers/phy/ralink/phy-ralink-usb.c

Source group: `group-002985-4889f7c5c280`
Grouped report: `Docs/researches/groups/group-002985-4889f7c5c280_research.md`

## `sources/bpf-next/drivers/phy/ralink/phy-ralink-usb.c`
- Purpose: Ralink/MediaTek USB2 PHY driver that gates clocks via syscon, switches USB0 into host mode, toggles device/host reset lines, and optionally programs extra MT7628 analog registers.
- Important symbols/config: match data encodes the clock-enable bitmask for each compatible. `ralink_usb_phy_init()` is only used when a dedicated MMIO resource exists and writes a fixed analog sequence into U2 PHY registers.
- Dependencies/integration: generic PHY, syscon regmap, two reset lines (`host`, `device`), and optional platform MMIO resource for MT7628-class hardware.
- Runtime behavior: `power_on()` enables PHY clocks in `CLKCFG1`, forces host mode in `SYSCFG1`, deasserts resets, waits 10 ms, optionally initializes extra PHY registers, then logs USB wake/UTMI width status. `power_off()` disables the clock bits and reasserts resets.
- Risks/study notes: behavior is strongly SoC-specific and mostly hard-coded. There is no locking around syscon updates, and `power_on()` logs status on every invocation rather than once at probe.
