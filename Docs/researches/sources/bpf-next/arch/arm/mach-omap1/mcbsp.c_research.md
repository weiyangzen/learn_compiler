# Research: sources/bpf-next/arch/arm/mach-omap1/mcbsp.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/mcbsp.c`
Purpose: registers OMAP1 McBSP instances as platform devices with SoC-specific MMIO/IRQ/DMA resources and DSP clock gating hooks. Important symbols: `omap1_mcbsp_request/free()`, `omap1_mcbsp_ops`, `omap15xx_mcbsp_res`, `omap16xx_mcbsp_res`, `omap_mcbsp_register_board_cfg()`, `omap1_mcbsp_init()`. Dependencies/integration: ties into the clock framework (`api_ck`, `dsp_ck`), DSP reset register `DSP_RSTCT2`, ASoC McBSP platform data, and platform bus. Risks/study notes: DSP clock lifecycle is reference-counted manually with `dsp_use`; failure paths mostly skip devices silently, so missing channels may degrade functionality without hard failure.
