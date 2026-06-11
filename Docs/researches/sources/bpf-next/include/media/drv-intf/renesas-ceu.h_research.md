# Research: sources/bpf-next/include/media/drv-intf/renesas-ceu.h

Source group: `group-003826-e345f79e0413`
Grouped report: `Docs/researches/groups/group-003826-e345f79e0413_research.md`

## `sources/bpf-next/include/media/drv-intf/renesas-ceu.h`
Purpose: small platform-data header for Renesas CEU camera host with up to two async subdevices. Important symbols: `CEU_MAX_SUBDEVS`, `struct ceu_async_subdev`, `struct ceu_platform_data`. Dependencies: board/platform code passes this into the CEU driver; no external helper APIs appear here. Risks/study notes: fixed-size arrays and raw bus/i2c wiring fields reflect pre-DT configuration style, so correctness depends on matching platform wiring exactly.
