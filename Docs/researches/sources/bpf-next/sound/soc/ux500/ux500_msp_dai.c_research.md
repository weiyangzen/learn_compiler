# Research: sources/bpf-next/sound/soc/ux500/ux500_msp_dai.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/soc/ux500/ux500_msp_dai.c`
- Purpose: ALSA DAI driver for the Ux500 MSP block, translating ASoC formats/TDM settings into `ux500_msp_config`, managing clocks/regulator/OPP, and binding DMAengine metadata.
- Important symbols: `setup_*` helpers build protocol descriptors and clocking for I2S or DSP_A/B PCM; `ux500_msp_dai_prepare()` opens/configures the MSP and raises APE OPP based on computed bit clock; `ux500_msp_dai_set_dai_fmt()` and `ux500_msp_dai_set_tdm_slot()` validate/store stream format policy; `ux500_msp_drv_probe()` allocates drvdata, gets regulator/clocks, initializes MSP core, registers component, then registers the PCM platform.
- Dependencies/integration: sits above `ux500_msp_i2s.c` hardware control and beside `ux500_pcm.c` DMA platform. Machine drivers call its DAI ops to select format/slots/sysclk.
- Risks: some inversion combinations are accepted in `set_dai_fmt()` (`IB_IF`) but `setup_clocking()` only handles `NB_NF` and `NB_IF`; `prepare()` ignores the return value of `setup_msp_config()` and proceeds with possibly incomplete config.
- Study notes: this is the main policy layer for Ux500 audio; follow `drvdata->fmt`, `slots`, `tx_mask`, `rx_mask`, and `master_clk` through the helper chain.
