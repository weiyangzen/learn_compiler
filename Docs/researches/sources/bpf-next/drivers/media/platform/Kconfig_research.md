# Research: sources/bpf-next/drivers/media/platform/Kconfig

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/Kconfig`
- Top-level Kconfig menu for `drivers/media/platform`; gates all platform-specific media drivers behind `MEDIA_PLATFORM_DRIVERS`.
- Splits the subtree into functional buckets: `V4L_PLATFORM_DRIVERS`, `SDR_PLATFORM_DRIVERS`, `DVB_PLATFORM_DRIVERS`, and `V4L_MEM2MEM_DRIVERS`.
- Defines two non-SoC ancillary options here: `VIDEO_MEM2MEM_DEINTERLACE` and `VIDEO_MUX`, with explicit subsystem selects such as `V4L2_MEM2MEM_DEV`, `VIDEOBUF2_DMA_CONTIG`, `MEDIA_CONTROLLER`, `REGMAP`, `V4L2_FWNODE`.
- Integration role is mostly menu plumbing plus alphabetical inclusion of per-vendor Kconfig files via `source`.
- Study note: enable paths are layered; many downstream drivers only become visible if both the media class option and the relevant bucket option are enabled.
