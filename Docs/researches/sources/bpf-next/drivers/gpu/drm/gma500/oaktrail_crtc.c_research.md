# Research: sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_crtc.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/oaktrail_crtc.c`
- Purpose: Oaktrail-specific CRTC helper implementation: PLL search, DPMS, mode programming, and plane base setup for LVDS/MIPI/SDVO/HDMI cases.
- Key symbols/config: `mrst_limits[]`, `oaktrail_m_converts[]`, `mrst_limit()` and the two PLL search helpers drive clock programming; `oaktrail_crtc_dpms()` toggles DPLL/pipe/plane and rewrites FIFO watermark registers; `oaktrail_crtc_mode_set()` programs timing registers, scaling behavior, DPLL, pipe, and plane; `oaktrail_pipe_set_base()` sets stride/surface/format from framebuffer metadata.
- Dependencies/integration/risks: depends on runtime power wrappers, `psb_offset` register maps, and HDMI helpers for the HDMI-specialized path; exported as `oaktrail_helper_funcs` and selected via `oaktrail_chip_ops`. Risk/study note: MIPI short-circuits before PLL programming, so that path must be understood with encoder-side code; watermark values are hardcoded from EMGD comments rather than derived.
