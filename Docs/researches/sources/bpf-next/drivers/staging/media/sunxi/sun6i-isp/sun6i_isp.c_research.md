# Research: sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.c`
Top-level sun6i ISP platform driver: coherent table allocation for load/save/LUT/DRC/stats, V4L2/media-device setup, interrupt handling, state-sync orchestration, resource/clock/reset/IRQ/PM setup, and variant/DT binding. Important design point is the explicit load-buffer state machine: capture/params changes are staged in memory and latched by hardware on `PARA_READY`/`PARA_LOAD`. Risks are strong dependence on ISR chronology assumptions, multiple coherent tables sized purely by variant constants, and runtime PM/clock exclusivity being mandatory for correct startup.
