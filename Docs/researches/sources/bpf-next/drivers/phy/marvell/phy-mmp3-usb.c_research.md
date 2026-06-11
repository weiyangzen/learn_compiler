# Research: sources/bpf-next/drivers/phy/marvell/phy-mmp3-usb.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-mmp3-usb.c`
- Purpose: MMP3 USB2 PHY init/calibration driver with different register programming for A0 vs B0 silicon.
- Important symbols: `u2o_get/set/clear()` wrap read-modify-write with posted-read flushes; `mmp3_usb_phy_init()` programs PLL/TX/RX/ANA/OTG; `mmp3_usb_phy_calibrate()` performs timed VCO/TX RCAL sequencing and polls `USB2_PLL_READY_MASK_MMP3`.
- Dependencies/integration: generic PHY with `.init` and `.calibrate`, MMP CPU revision helpers from `linux/soc/mmp/cputype.h`, MMIO resource, OF provider.
- Risks: unsupported revisions return `-ENODEV`; no explicit power-off path; timing is hardcoded from vendor diagrams and would be fragile to IP revisions.
- Study notes: the comments document the calibration waveform timing, which is the main non-obvious behavior in the file.
