# Research: sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform-pcm.c

Source group: `group-004357-02f13584ea08`
Grouped report: `Docs/researches/groups/group-004357-02f13584ea08_research.md`

## `sources/bpf-next/sound/soc/intel/atom/sst-mfld-platform-pcm.c`
- Purpose: Main ASoC platform driver for PCM, compressed playback, backend SSP DAIs, and DSP registration handoff.
- Important symbols: Global `struct sst_device *sst`, registration helpers `sst_register_dsp()` / `sst_unregister_dsp()`, stream setup helpers `sst_fill_stream_params()`, DAI ops tables, `sst_soc_platform_drv`, and suspend/resume hooks `sst_soc_prepare()` / `sst_soc_complete()`.
- Configuration: `dpcm_strm_map[]` hardwires FE device/stream direction to firmware `device_id`/`task_id`. `sst_platform_pcm_hw` constrains PCM buffers and features; DAI array declares FE and BE endpoints like `media-cpu-dai`, `compress-cpu-dai`, `ssp0-port`, `ssp2-port`.
- Dependencies: Calls into `sst-atom-controls.c` for DSP graph/control init and gain muting, and into `sst_drv_interface.c`/`sst_stream.c` through `sst->ops`. Depends on `struct sst_platform_data` from platform probe.
- Integration role: Owns ALSA-facing PCM/compress/DAI registration and the global DSP pointer shared with the SST core. It bridges FE prepare/trigger/pointer logic and BE SSP programming.
- Risks: Global `sst` means a single registered DSP instance for the whole platform driver; `sst_media_open()` unlock path is subtle but correct only because `goto out_ops` handles the locked case; power-down happens before stream close in close/free paths; stream mapping ignores `sdev` argument in visible `sst_get_stream_mapping()`.
- Study notes: Read this as the top-level orchestrator for the Atom SST stack. FE audio uses `sst_media_*`, compress uses `sst_platform_compress_ops`, and BE links rely on control-layer SSP/message helpers.
