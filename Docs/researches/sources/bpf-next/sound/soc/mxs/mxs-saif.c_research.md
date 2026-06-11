# Research: sources/bpf-next/sound/soc/mxs/mxs-saif.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/mxs/mxs-saif.c`
Purpose: Core SAIF CPU DAI driver for MXS/i.MX28, handling shared-master clocking, stream format, trigger sequencing, IRQs, and clock-provider registration. Important symbols: global `mxs_saif[2]` plus `master_id` model shared clock ownership; `mxs_saif_set_clk()` enforces shared-rate constraints and programs 384x/512x and MCLK oversampling; DAI ops implement sysclk, format, hw_params, prepare/trigger with direct MMIO; `mxs_saif_mclk_init()` registers an exported divider clock for SAIF0. Dependencies: `mxs-saif.h` register macros, `mxs_pcm_platform_register()`, clock framework, IRQs, OF alias/master phandle parsing, and ASoC core. Integration role: platform driver for `"fsl,imx28-saif"` supplying both DAI and PCM support, and also exporting MCLK helpers to board drivers. Risks/study notes: extensive raw MMIO sequencing and shared-global state mean concurrency and error recovery are subtle; comments document hardware quirks such as EXTMASTER internal-logic clocking and mandatory RX/TX priming writes/reads.
