# Research: sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_reg.h

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/mgag200/mgag200_reg.h`
Purpose: ABI-critical register and bitfield definition header for MGA/MMIO/DAC/PLL programming. Important symbols: thousands of `MGAREG_*`, `MGA1064_*`, PCI option bits, CRTC/DAC register addresses, and format/clock control fields used throughout the driver. Dependencies/integration: every mgag200 source relies on these values via macros in `mgag200_drv.h`. Risks/study notes: many driver behaviors are only understandable by cross-referencing this file; changes here would silently alter register programming across all variants.
