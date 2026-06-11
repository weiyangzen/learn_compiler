# Research: sources/bpf-next/drivers/gpu/drm/sti/Kconfig

Source group: `group-001804-d18194b1c3d1`
Grouped report: `Docs/researches/groups/group-001804-d18194b1c3d1_research.md`

## `sources/bpf-next/drivers/gpu/drm/sti/Kconfig`
Purpose: enable the STMicroelectronics stiH4xx DRM subsystem. It selects reset control, KMS, GEM DMA, panel, firmware, and optional HDMI audio codec support; integration role is a broader SoC graphics stack rather than the isolated AWG helper. Study note: conditional audio selection means display enablement can also affect sound-related build composition.
