# Research: sources/bpf-next/sound/soc/ti/udma-pcm.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/udma-pcm.c`
Udma-specific analogue of `sdma-pcm.c`, with larger `buffer_bytes_max`/`periods_max` and no custom channel-name logic. `udma_pcm_platform_register()` directly registers a DMAengine PCM using a static config. Dependencies are DMAengine PCM core only. Risk is mostly inherited policy: effectively unbounded buffer size relies on lower layers to impose sane limits. Study notes: there is no half-duplex helper path here; it assumes standard channel discovery.
