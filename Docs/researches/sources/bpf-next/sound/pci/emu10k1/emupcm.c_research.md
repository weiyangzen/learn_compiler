# Research: sources/bpf-next/sound/pci/emu10k1/emupcm.c

Source group: `group-004246-b5c4c083fe7d`
Grouped report: `Docs/researches/groups/group-004246-b5c4c083fe7d_research.md`

## `sources/bpf-next/sound/pci/emu10k1/emupcm.c`

- Purpose: ALSA PCM implementation for EMU10K1-family devices, covering standard playback/capture, EFX multichannel playback/capture, MIC capture, and FX8010/TRAM-backed playback paths.
- Important symbols:
  - `snd_emu10k1_playback_*`, `snd_emu10k1_capture_*`, `snd_emu10k1_efx_playback_*` implement ALSA `snd_pcm_ops`.
  - `snd_emu10k1_pcm_channel_alloc()` allocates core voices plus an `extra` IRQ voice used to emulate arbitrary period counts because hardware loop IRQs are limited.
  - `snd_emu10k1_pcm_init_voice()`/`_voices()` program voice registers, routing, send amounts, interpolation ROM selection, and silence mappings.
  - `snd_emu10k1_fx8010_*` implements indirect/TRAM playback using DSP GPRs and IRQ handlers.
  - Static HW descriptions (`snd_emu10k1_playback`, `snd_emu10k1_capture`, `snd_emu10k1_capture_efx`, `snd_emu10k1_efx_playback`) define exposed ALSA capabilities.
- Dependencies/configuration:
  - Heavy reliance on `snd_emu10k1_ptr_*`, `snd_emu10k1_voice_*`, `snd_pcm_lib_*`, FX8010 helpers, and many register/bit macros from `sound/emu10k1.h`.
  - Behavior is variant-sensitive: `emu->audigy`, `emu->card_capabilities->emu_model`, `emu->emu1010.word_clock`, and `emu->iommu_workaround` change rate constraints, routing, voice setup, and DMA sizing.
- Integration role:
  - Bridges ALSA PCM runtime state to EMU hardware voices, DMA/PTB mappings, interrupt delivery, and mixer controls.
  - Registers multiple PCM devices via `snd_emu10k1_pcm()`, `_pcm_multi()`, `_pcm_mic()`, `_pcm_efx()`.
- Risks:
  - Timing-sensitive playback start logic depends on cache/interpolator compensation and synchronized loop-stop release; failures can return `-EAGAIN`/`-EIO`.
  - Capture buffer size encoding is table-driven and asserts on unexpected sizes.
  - State is split across runtime, `epcm`, mixer structs, and global interrupt callbacks; close/open ordering errors would be easy to introduce.
- Study notes: focus on `extra` voice period IRQ design, the `resume_pos`/cache compensation math in pointer+trigger paths, and the separate Sound Blaster vs E-MU handling branches.
