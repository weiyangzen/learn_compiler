# Research: sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_drv.c

Source group: `group-001641-fcce6a86f6ce`
Grouped report: `Docs/researches/groups/group-001641-fcce6a86f6ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_drv.c`
Purpose: top-level Freescale DCU DRM platform driver, wiring probe/remove, IRQs, PM suspend/resume, and DRM driver registration. Important symbols: `legacyfb_depth` module param, `fsl_dcu_regmap_config`, `fsl_dcu_load/unload`, `fsl_dcu_drm_probe`, SoC match data for `ls1021a`/`vf610`; probe builds `regmap`, enables `dcu`/pixel clocks, optionally enables SCFG pixclk, allocates `drm_device`, then registers fbdev via `drm_client_setup_with_color_mode`. Dependencies/integration: uses regmap/syscon, common DRM helpers, `fsl_dcu_drm_modeset_init`, plane init on resume, and optional `fsl_tcon`; risks/study notes: cleanup ordering is fragile (`load` error path mixes poll/mode_config/private teardown), comment notes unconditional PIXCLK power cost, `"legancy"` fallback binding uses DCU clock as pixel input, and `fsl_tcon_free()` is never called here.
