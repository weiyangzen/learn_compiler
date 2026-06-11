# Research: sources/bpf-next/drivers/phy/sunplus/phy-sunplus-usb2.c

Source group: `group-002989-022cc0e37fa7`
Grouped report: `Docs/researches/groups/group-002989-022cc0e37fa7_research.md`

## `sources/bpf-next/drivers/phy/sunplus/phy-sunplus-usb2.c`
- Purpose: SP7021 USB2 PHY driver that performs clock/reset bring-up, OTP-based disconnect-voltage tuning, charger config, and PLL toggling.
- Important symbols: `update_disc_vol()` reads NVMEM cell `"disc_vol"` and writes `CONFIG7`; `sp_uphy_init()` programs many magic values across PHY and “moon4” register blocks; `sp_uphy_power_on/off()` toggle PLL power-off selector bits with delays.
- Dependencies/config: named MMIO resources `"phy"` and `"moon4"`, one clock, one exclusive reset, optional DT property `sunplus,disc-vol-addr-off`, optional NVMEM cell.
- Integration role: low-level USB2 PHY provider for SP7021 controllers.
- Risks/study notes: `update_disc_vol()` does not clearly initialize `set` if cell lookup fails without `-EPROBE_DEFER`; it later falls back when `IS_ERR(otp_v) || set == 0`, but the `set` read path deserves careful review. Many writes are full-register magic constants, so ABI is tightly coupled to this hardware generation.
