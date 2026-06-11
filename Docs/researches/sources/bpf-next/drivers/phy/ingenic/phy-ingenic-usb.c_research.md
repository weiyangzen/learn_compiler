# Research: sources/bpf-next/drivers/phy/ingenic/phy-ingenic-usb.c

Source group: `group-002976-125cfcf1bc43`
Grouped report: `Docs/researches/groups/group-002976-125cfcf1bc43_research.md`

## `sources/bpf-next/drivers/phy/ingenic/phy-ingenic-usb.c`
- Purpose: Multi-SoC Ingenic USB PHY driver covering several JZ/X chips with per-SoC register presets and shared power/clock/regulator/mode handling.
- Important symbols/configuration: `struct ingenic_soc_info`, SoC init hooks (`jz4770_usb_phy_init`, `x1830_usb_phy_init`, etc.), shared ops `ingenic_usb_phy_init/exit/power_on/power_off/set_mode`. `set_mode()` toggles host/device/OTG behavior through `USBPCR` bits.
- Dependencies/integration: Needs one MMIO region, one clock, one `vcc` regulator, and OF match data that supplies the SoC-specific init function.
- Risks/study notes: The per-SoC init routines program quite different semantics into the same register block, so match-data correctness is essential. `ingenic_usb_phy_exit()` disables the regulator even though `power_off()` also does; upper-layer call ordering matters to avoid imbalance.
