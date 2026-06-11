# Research: sources/bpf-next/sound/soc/sof/pcm.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/pcm.c`
- Purpose: ALSA PCM component implementation for SOF, handling open/close, hw_params/hw_free, prepare, trigger, pointer, topology load, and DMA buffer preallocation.
- Important symbols/configuration: `sof_pcm_hw_params()` boots DSP on demand, prepares widget lists, configures host DMA, and creates page tables; `sof_pcm_prepare()` finalizes widget setup and issues IPC-specific hw_params; `sof_pcm_trigger()` coordinates platform DMA triggers with IPC ordering; `sof_pcm_new()` preallocates SG buffers from topology caps.
- Dependencies/integration: heavily depends on `sof-audio.c` widget/pipeline walkers, IPC-specific `pcm_ops` and `tplg_ops`, PM boot helper `snd_sof_boot_dsp_firmware()`, and platform DMA callbacks from `ops.h`.
- Risks: repeated `hw_params()` and xrun recovery paths are complex; stop/pause ordering varies by IPC flavor; period elapsed is deferred to workqueue explicitly to avoid IPC timeout races from interrupt context.
- Study notes: this is the best place to study FE PCM lifecycle and how SOF coordinates ALSA, topology, platform DMA, and firmware IPC.
