# Research: sources/bpf-next/sound/soc/fsl/fsl_qmc_audio.c

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_qmc_audio.c`
- Purpose: ASoC PCM/component layer on top of QUICC/QE QMC transparent channels, with one DAI per DT child and DMA buffer handling driven by QMC channel callbacks.
- Important symbols/config: `qmc_dai` models one logical audio interface backed by one or more QMC channels; `qmc_dai_prtd` tracks per-substream DMA windowing; PCM callbacks submit read/write descriptors with `qmc_chan_*_submit`; constraint helpers derive valid channel counts and sample formats from available 8-bit timeslots.
- Dependencies/integration: depends on the QE/QMC API (`qmc_chan_get_info`, `qmc_chan_start/stop/reset`, submit callbacks), managed DMA buffer allocation, and DT children containing `reg` and `fsl,qmc-chan` phandles. It registers a multi-DAI ASoC component rather than a separate PCM DMA engine.
- Risks/study notes: completion callbacks immediately resubmit the next period, so correctness depends on `qmc_chan_stop/reset` preventing late callbacks after STOP/PAUSE; supported formats intentionally exclude little-endian sample formats; `qmc_dai_get_data()` uses `index > num_dais` rather than `>=`, which is a visible bounds-check smell even if normal call flow keeps indices valid.
