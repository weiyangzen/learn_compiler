# Research: sources/bpf-next/sound/soc/soc-generic-dmaengine-pcm.c

Source group: `group-004386-d18027f8b087`
Grouped report: `Docs/researches/groups/group-004386-d18027f8b087_research.md`

## `sources/bpf-next/sound/soc/soc-generic-dmaengine-pcm.c`
- Purpose: generic ASoC PCM component wrapper over Linux `dmaengine`, handling channel acquisition, runtime `snd_pcm_hardware` setup, DMA slave config, buffer provisioning, pointer reporting, and register/unregister lifecycle.
- Important symbols/config:
  - `prealloc_buffer_size_kbytes` module param defaults preallocated DMA buffer sizing.
  - Local quirk `SND_DMAENGINE_PCM_FLAG_NO_RESIDUE` marks DMA engines that cannot report transfer residue accurately.
  - `snd_dmaengine_pcm_prepare_slave_config()` is the exported default helper translating `hw_params` plus `snd_dmaengine_dai_dma_data` into `dma_slave_config`.
  - `dmaengine_pcm_new()` acquires channels from DT names, compat callbacks, or filter functions and sets managed IRAM buffers via `snd_pcm_set_managed_buffer()`.
  - Two component driver variants exist: normal and `process`-enabled (`dmaengine_copy()` path).
- Dependencies:
  - ALSA SoC runtime/component APIs, `sound/dmaengine_pcm.h`, Linux DMAengine APIs, OF channel lookup, and DAI DMA metadata from `snd_soc_dai_get_dma_data()`.
  - Several paths hard-stop on `rtd->dai_link->num_cpus > 1`; multicpu links are explicitly unsupported here.
- Integration role:
  - Exports `snd_dmaengine_pcm_register()` / `snd_dmaengine_pcm_unregister()` for platform drivers to attach a generic DMA-backed PCM component.
  - Bridges SoC DAI metadata into DMA constraints and delegates data movement/state transitions to shared `snd_dmaengine_pcm_*` helpers.
- Risks:
  - `NO_RESIDUE` is set per-component if any channel lacks residue support, so mixed-capability streams share the degraded pointer mode.
  - Half-duplex reuses one channel for both directions; driver expectations must match.
  - Compat and DT channel acquisition are permissive except for `-EPROBE_DEFER`; missing one-direction channels become runtime errors only when a stream exists.
- Study notes:
  - Follow `snd_dmaengine_pcm_config` callbacks (`prepare_slave_config`, `compat_request_channel`, `process`) to understand board-specific extension points.
  - `dmaengine_pcm_set_runtime_hwparams()` is the core place where DMA capabilities become ALSA constraints.
