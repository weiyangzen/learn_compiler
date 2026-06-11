# Research: sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xx_reg.h

Source group: `group-003488-150030b6da1d`
Grouped report: `Docs/researches/groups/group-003488-150030b6da1d_research.md`

## `sources/bpf-next/drivers/video/fbdev/mb862xx/mb862xx_reg.h`
Central register and bitfield map for Fujitsu MB862xx/MB86297 graphics controllers, covering host, display, I2C, capture, and DRAM-control blocks. Its integration role is foundational: all MB862xx sources program hardware through these offsets and masks, so it effectively defines the binary interface to the ASIC; study note: constants distinguish Coral/Lime-era layout from Carmine-specific blocks and are essential for tracing MMIO writes in the rest of the driver.
