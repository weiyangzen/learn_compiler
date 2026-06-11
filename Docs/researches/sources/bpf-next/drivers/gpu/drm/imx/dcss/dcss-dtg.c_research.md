# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dtg.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dtg.c`
- Purpose: programs the DCSS timing generator (DTG): display timing windows, per-channel placement, alpha/blending policy, and line-based IRQs used for vblank plus context-loader kicks.
- Important symbols/config: `struct dcss_dtg`; control bits in `DCSS_DTG_TC_CONTROL_STATUS` (`DTG_START`, `CH{1,2,3}_EN`, `CH1_ALPHA_SEL`, `DEFAULT_FG_ALPHA_*`); line IRQ bits `LINE0_IRQ`/`LINE1_IRQ`; `dcss_dtg_sync_set()` derives DTG/display rectangles from `struct videomode`.
- Dependencies: relies on `dcss_ctxld_*` for deferred register programming, `dcss_writel/readl/update` MMIO helpers, `clk_*` for pixel clock changes, and DRM plane alpha/format info from higher layers.
- Integration role: plane code calls `dcss_dtg_plane_pos_set()`, `dcss_dtg_plane_alpha_set()`, and `dcss_dtg_ch_enable()`; CRTC/display bring-up uses `dcss_dtg_sync_set()`, `dcss_dtg_enable()`, and IRQ toggles.
- Risks: `dcss_dtg_plane_pos_set()` uses `p_lrc_x = p_ulc_x + pw` and `p_lrc_y = p_ulc_y + ph` without obvious `-1`, so correctness depends on hardware coordinate conventions; `dcss_dtg_write()` writes directly only before `in_use`, then depends on ctxld ordering; IRQ enable state is tracked manually in `ctxld_kick_irq_en`.
- Study note: read this with the ctxld implementation and the DCSS CRTC path, because the key behavior is not raw MMIO but “write-through + queued context load” sequencing.
