# Research: sources/bpf-next/drivers/media/i2c/alvium-csi2.h

Source group: `group-002131-43e722e4cbea`
Grouped report: `Docs/researches/groups/group-002131-43e722e4cbea_research.md`

## `sources/bpf-next/drivers/media/i2c/alvium-csi2.h`
- Purpose: shared register/ABI definition header for the Alvium CSI-2 driver, covering BCRM/GenCP offsets, format enums, capability bitfields, control state, and `struct alvium_dev`.
- Important symbols: `REG_BCRM_V4L2_*` macros encode “BCRM-relative” register addresses; `enum alvium_mipi_fmt`, `enum alvium_av_mipi_bit`, and `enum alvium_av_bayer_bit` underpin format filtering; `struct alvium_avail_feat`, `struct alvium_avail_mipi_fmt`, and `struct alvium_avail_bayer` mirror hardware inquiry registers as bitfields.
- Dependencies/integration: depends on V4L2 CCI, controls, fwnode, subdev, regulator, and kernel bit helpers; the layout of `struct alvium_dev` matches the state populated and consumed by the `.c` driver.
- Risks/study notes: bitfield structs are used by type-punning raw register values in the `.c` file, so endianness/layout assumptions matter; `REG_BCRM_HEARTBEAT_RW` and GenCP registers are plain `CCI_REG*` rather than BCRM-relative, which explains the special address remap path.
