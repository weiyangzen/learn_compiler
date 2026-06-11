# Research: sources/bpf-next/drivers/media/test-drivers/vivid/Kconfig

Source group: `group-002236-23487267c2c7`
Grouped report: `Docs/researches/groups/group-002236-23487267c2c7_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vivid/Kconfig`
- Purpose: build-time feature configuration for the VIVID virtual test driver and optional CEC/OSD support.
- Important symbols/config: `VIDEO_VIVID` selects font support, vmalloc and dma-contig vb2 allocators, TPG, and media controller; `VIDEO_VIVID_CEC`; `VIDEO_VIVID_OSD`; `VIDEO_VIVID_MAX_DEVS`.
- Dependencies/integration/risk: explains several expectations in `vivid-core.c`, especially font availability, CEC conditionals, framebuffer support, and static max-device sizing. Raising `VIDEO_VIVID_MAX_DEVS` increases global/static array footprints in the driver.
