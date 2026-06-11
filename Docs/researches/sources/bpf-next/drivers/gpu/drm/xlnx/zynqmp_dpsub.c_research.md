# Research: sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dpsub.c

Source group: `group-001846-8a9b55e4a612`
Grouped report: `Docs/researches/groups/group-001846-8a9b55e4a612_research.md`

## `sources/bpf-next/drivers/gpu/drm/xlnx/zynqmp_dpsub.c`
- Purpose: top-level platform driver for the ZynqMP DP subsystem, handling clocks, DT port parsing, power management, probe/remove/shutdown sequencing, and composition of DP, display, DRM, and audio submodules.
- Important symbols: `zynqmp_dpsub_init_clocks()` selects PS vs PL video/audio clocks; `zynqmp_dpsub_parse_dt()` computes connected port bitmap and chooses DMA vs live mode; `zynqmp_dpsub_probe()` sequences `zynqmp_dp_probe()` before `zynqmp_disp_probe()`, bridge registration, DRM init, and optional audio init.
- Dependencies: platform/OF/runtime PM/DRM bridge helpers plus all local subsystem modules.
- Integration role: orchestration layer that owns `struct zynqmp_dpsub` and determines global operating mode.
- Risks: backward-compat DT fallback treats missing `ports` as DP-output-only + DMA-enabled; only one live video input is supported and live audio/output-to-PL are ignored with warnings; cleanup ownership depends on whether `dpsub->drm` was created, which makes error paths nontrivial.
- Study notes: DT connectivity directly determines whether the display controller runs in live mode or memory/DMA mode.
