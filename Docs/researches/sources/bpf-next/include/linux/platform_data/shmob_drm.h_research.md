# Research: sources/bpf-next/include/linux/platform_data/shmob_drm.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/shmob_drm.h`
Purpose: SH Mobile DRM platform-data header. Key symbols: `enum shmob_drm_clk_source`, panel/interface structs, and `struct shmob_drm_platform_data`. Depends on `videomode.h`; integration role is describing panel timing, bus format, divider, and clock source for the display pipeline. Risks/study: `bus_fmt` uses media-bus constants but is stored as plain `unsigned int`.
