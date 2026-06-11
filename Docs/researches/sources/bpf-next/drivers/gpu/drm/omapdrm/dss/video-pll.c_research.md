# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/video-pll.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/video-pll.c`
Backend for DRA7 video PLLs using the generic DSS PLL framework and extra clock-control registers. `dss_video_pll_enable()`/`disable()` manage DSS runtime PM, SCP clock gating, PLL power state, and reset-done waits; `dss_video_pll_init()` maps named resources and registers either `video0` or `video1`. Depends on `pll.c` type-A programming, regulators/clocks/platform resources, and DRA7-specific hardware limits/errata flags. Risk: this code assumes DRA7 behavior like fixed-delay power enable and errata workarounds, so portability beyond the declared hardware table is low.
