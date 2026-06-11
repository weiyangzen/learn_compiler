# Research: sources/bpf-next/sound/soc/intel/avs/pcm.c

Source group: `group-004359-2087305650ab`
Grouped report: `Docs/researches/groups/group-004359-2087305650ab_research.md`

## `sources/bpf-next/sound/soc/intel/avs/pcm.c`
- Purpose: implements ALSA SoC PCM/DAI component behavior for AVS FE/BE streams, HDA/non-HDA backends, topology loading, suspend/resume path recreation, and dynamic DAI registration.
- Important symbols: `struct avs_dma_data` stores per-substream path, stream, and constraint state; FE/BE DAI ops (`avs_dai_fe_ops`, `avs_dai_hda_be_ops`, etc.); topology/component probe helpers; PM helpers that replay `hw_params`/`prepare`.
- Dependencies: ALSA SoC DPCM APIs, HDA extended stream/link APIs, path management, topology parsing, utility helpers, debugfs, PM runtime, and HDA codec helpers.
- Integration role: orchestrates actual audio stream lifecycle around DSP paths, HDA host/link streams, and topology-selected route variants. It also registers DMIC/I2S/HDA CPU DAIs based on discovered hardware.
- Risks/study notes: FE and BE ordering is deliberately asymmetric for bind/unbind and suspend/resume; `ignore_suspend` drives low-power path accounting and PM bypasses; HDA capture toggles `L1SEN` to avoid clipping; topology fallback logic rewrites `mach->tplg_filename` for missing HDA topologies; many callbacks short-circuit if `data->path` already exists to tolerate repeated ALSA sequencing.
