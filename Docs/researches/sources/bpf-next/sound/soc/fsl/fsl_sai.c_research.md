# Research: sources/bpf-next/sound/soc/fsl/fsl_sai.c

Source group: `group-004354-abb774fee75a`
Grouped report: `Docs/researches/groups/group-004354-abb774fee75a_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_sai.c`
- Purpose: main Freescale/NXP SAI ASoC CPU-DAI driver. It programs serial format, clocks, TDM slot layout, FIFO/DMA setup, runtime PM, IRQ handling, and SoC-specific quirks.
- Important symbols/config:
  - `fsl_sai_rates` / `fsl_sai_rate_constraints`: allowed sample rates, later filtered against available PLL clocks.
  - Timestamp mixer controls in `fsl_sai_timestamp_ctrls`, enabled only when `VERID` advertises `FSL_SAI_VERID_TSTMP_EN`.
  - Format/clock setup path: `fsl_sai_set_dai_fmt_tr()`, `fsl_sai_set_dai_sysclk()`, `fsl_sai_set_bclk()`.
  - Stream config path: `fsl_sai_hw_params()`, `fsl_sai_trigger()`, `fsl_sai_hw_free()`.
  - DT dataline parsing: `fsl_sai_read_dlcfg()` plus `struct fsl_sai_dl_cfg`.
  - SoC tables `fsl_sai_*_data` and `fsl_sai_ids[]` drive FIFO depth, register layout, DMA style, PM QoS, MCLK quirks.
- Dependencies:
  - ALSA SoC core and dmaengine PCM APIs.
  - `regmap`, `clk`, `pinctrl`, runtime PM, syscon/IOMUXC, SCMI for i.MX95 audio-mix mode.
  - Local helpers from `fsl_utils.h` and optional `imx-pcm`.
- Integration role:
  - Registers up to three DAIs (`sai-tx-rx`, `sai-tx`, `sai-rx`) plus one component.
  - Chooses between `imx_pcm_dma_init()` and generic `snd_dmaengine_pcm_register()`.
  - Bridges DT properties such as `fsl,sai-asynchronous`, `fsl,sai-synchronous-rx`, `fsl,dataline`, `fsl,sai-mclk-direction-output`, `fsl,sai-amix-mode` into hardware state.
- Risks:
  - Clock/sync logic is intricate; `fsl_sai_dir_is_synced()` influences which side’s `CR2/CR4/CR5` gets programmed.
  - `RIGHT_J` format is explicitly unimplemented.
  - Probe mutates the global `fsl_sai_regmap_config` based on `reg_offset`; that pattern is easy to misuse if copied elsewhere.
  - Multi-FIFO and dataline selection rely on DT masks being internally consistent; invalid masks fail probe or `hw_params`.
  - Several reset/workaround paths reflect hardware errata (`mclk_with_tere`, repeated software reset on stop/resume).
- Study notes:
  - Read `fsl_sai_hw_params()` together with `fsl_sai.h` bit macros; most runtime behavior is encoded directly in `CR1..CR5`, `CSR`, and `MR`.
  - The driver treats playback as `TX==1`, capture as `RX==0`; that convention is used throughout arrays like `mclk_id[]`, `slots[]`, `slot_width[]`.
