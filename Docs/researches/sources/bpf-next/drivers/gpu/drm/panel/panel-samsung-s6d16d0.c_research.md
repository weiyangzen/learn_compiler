# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d16d0.c

Source group: `group-001764-b1e02b2a38d9`
Grouped report: `Docs/researches/groups/group-001764-b1e02b2a38d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6d16d0.c`
- Purpose: compact command-mode MIPI-DSI AMOLED panel driver for 864x480. It only does reset, TE enable, sleep exit, display on/off, and fixed mode publication.
- Important symbols/config: `struct s6d16d0` holds a single regulator and optional reset GPIO; probe sets explicit `hs_rate`/`lp_rate`, 2 lanes, RGB888, and `MIPI_DSI_CLOCK_NON_CONTINUOUS`; `prepare()` enables `vdd1`, pulses reset, enables TE at VBLANK, then exits sleep.
- Dependencies/integration/risks: integration is light, with OF compatible `samsung,s6d16d0` and ordinary `mipi_dsi_attach()`. Since there is no controller-specific init table, correctness depends on panel ROM defaults. Error unwinding is partial: failures after regulator enable do not disable the supply before returning.
