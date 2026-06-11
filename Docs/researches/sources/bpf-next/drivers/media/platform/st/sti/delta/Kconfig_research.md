# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/Kconfig

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/Kconfig`
- Purpose: Kconfig entry points for the DELTA decoder driver and its MJPEG subfeature.
- Important symbols: `VIDEO_STI_DELTA`, `VIDEO_STI_DELTA_MJPEG`, hidden aggregator `VIDEO_STI_DELTA_DRIVER`.
- Dependencies: requires `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, STI arch or `COMPILE_TEST`; selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `RPMSG`.
- Integration role: build-time gating for the decoder core and the only visible codec backend in this subset.
- Risks: actual module build depends on at least one codec option; `VIDEO_STI_DELTA_DRIVER` is implicitly driven by MJPEG support, so adding codecs would need Kconfig extension.
- Study notes: this file explains why `st-delta` only exists when MJPEG is enabled in the current code snapshot.
