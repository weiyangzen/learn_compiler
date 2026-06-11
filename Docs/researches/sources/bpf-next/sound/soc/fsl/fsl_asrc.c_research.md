# Research: sources/bpf-next/sound/soc/fsl/fsl_asrc.c

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_asrc.c`
- Purpose: core ASRC DAI driver for Freescale/NXP hardware. It owns registers, IRQs, clocks, runtime PM, pair allocation, pair configuration, and SoC-specific clock-map handling.
- Important symbols: `fsl_asrc_request_pair()` / `fsl_asrc_release_pair()` manage scarce pair/channel resources; `fsl_asrc_config_pair()` validates rates/formats/clocks and programs registers; `fsl_asrc_start_pair()` / `stop_pair()` drive conversion state; `fsl_asrc_dai_*` methods expose the ASRC as an ASoC DAI.
- Configuration surface: supported rates are hardcoded in `supported_asrc_rate`; DT requires `fsl,asrc-rate` and `fsl,asrc-format` or legacy `fsl,asrc-width`; i.MX8/i.MX95x variants also use SoC-specific `clk_map` tables and `fsl,asrc-clk-map`.
- Dependencies: `fsl_asrc.h`/`fsl_asrc_common.h` for register and shared object definitions, regmap, runtime PM, DMAengine PCM, and companion modules `fsl_asrc_dma.c` and `fsl_asrc_m2m.c`.
- Integration role: foundational provider for two front ends. ASoC playback/capture uses the exported DAI/component registration here plus DMA glue from `fsl_asrc_dma.c`; memory-to-memory conversion uses the function pointers initialized in `probe()`.
- Risks: `pair_priv->config` is pointed at stack-local `struct asrc_config` objects in both PCM and M2M prep paths, so correctness depends on immediate use only; divider/rate logic is strict for non-ideal mode and can reject valid board setups if clocks are not exact; runtime resume restores cached register state and restarts enabled pairs, which is sensitive to partial initialization.
- Study notes: the critical path is `hw_params -> fsl_asrc_select_clk() -> fsl_asrc_config_pair()`. Also note the split between “internal ratio” mode and “ideal ratio” mode when `inclk == INCLK_NONE`.
