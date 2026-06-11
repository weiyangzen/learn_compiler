# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccp2.c

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/ispccp2.c`
- Purpose: implements the OMAP3 ISP CCP2 receiver/V4L2 subdevice, handling both sensor-fed CCP2 input and memory-fed single-shot input, plus media-entity/video-node registration and ISR flow.
- Important symbols/config: `ccp2_if_enable()`, `ccp2_mem_enable()`, `ccp2_phyif_config()`, `ccp2_vp_config()`, `ccp2_lcx_config()`, `ccp2_mem_configure()`, `ccp2_s_stream()`, `ccp2_link_setup()`. Hard limits/macros define legal sink sizes, memory-channel geometry, DPCM/raw format encodings, and the `BIT_SET()` register-field helper.
- Dependencies: relies on `isp_reg_*` MMIO helpers and register definitions from `ispreg.h`, V4L2/media graph helpers, `omap3isp_video_*`, `omap3isp_sbl_*`, `omap3isp_csiphy_*`, pipeline helpers (`isp_pipeline_ready`, `omap3isp_pipeline_set_stream`, `omap3isp_module_sync_*`), and optional `vdds_csib` regulator control.
- Integration role: this is the CCP2 bridge between upstream sensor/media pads or memory buffers and downstream CCDC/video-port consumers. Format negotiation is narrow: sink accepts RAW10 or DPCM8/RAW10, source is effectively forced to RAW10. Streaming path splits into continuous sensor mode vs single-shot memory mode.
- Risks: `ccp2_if_configure()` ignores the return value of `v4l2_subdev_call(...g_skip_top_lines...)`; `ccp2_s_stream()` calls `ccp2_if_configure()` without checking its return before enabling hardware; `ccp2_link_setup()` uses a pad-index bit hack (`2 << 16`) to distinguish remote subdevs; output enum includes `CCP2_OUTPUT_MEMORY` but visible code only supports CCDC/video-port output.
- Study notes: bandwidth throttling is adjusted from pipeline clocks/frame interval in `ccp2_adjust_bandwidth()`. Memory mode can transparently enable DPCM decompression when sink/source codes differ. The buffer ISR only handles EOF for LCM, marks pipeline idle input, and restarts single-shot pipelines if ready.
