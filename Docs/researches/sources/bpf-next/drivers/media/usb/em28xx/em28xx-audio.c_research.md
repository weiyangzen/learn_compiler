# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-audio.c

Source group: `group-002253-27b214ffbde3`
Grouped report: `Docs/researches/groups/group-002253-27b214ffbde3_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-audio.c`
- Purpose: ALSA/vendor-audio extension for em28xx devices with `EM28XX_USB_AUDIO_VENDOR`; it exposes a fixed-format capture PCM device, manages isochronous USB audio URBs, and surfaces AC97 mixer controls.
- Important symbols/configuration:
  - `debug` module param gates `dprintk`.
  - `EM28XX_MAX_AUDIO_BUFS`, `EM28XX_MIN_AUDIO_PACKETS` bound URB layout.
  - `snd_em28xx_hw_capture` hard-codes `S16_LE`, stereo, `48000` Hz, with period bounds derived from a nominal 64-packet design; runtime constraints are later tightened from `dev->adev.period`.
  - `audio_ops` registers the extension via `em28xx_register_extension`.
- Data path and lifecycle:
  - `em28xx_audio_urb_init()` inspects interface altsetting `1` or `7`, finds `EM28XX_EP_AUDIO`, computes endpoint packet size, interval, URB count, packet count, and `adev.period`, then allocates coherent DMA-backed isoc URBs.
  - `snd_em28xx_capture_open()` selects USB altsetting when needed, configures analog audio through `em28xx_audio_analog_set()`, installs period constraints, and stores `capture_pcm_substream`.
  - `snd_em28xx_capture_trigger()` flips `stream_started` and defers start/stop to `audio_trigger()` workqueue, which calls `em28xx_init_audio_isoc()` / `em28xx_deinit_isoc_audio()`.
  - `em28xx_audio_isocirq()` copies each isoc packet into ALSA’s ring buffer, handles wraparound, updates `hwptr_done_capture` and `capture_transfer_done`, calls `snd_pcm_period_elapsed()`, then resubmits the URB.
- Mixer/control layer:
  - `em28xx_vol_get/put` and mute variants proxy AC97 registers through `em28xx_read_ac97()` / `em28xx_write_ac97()`.
  - `em28xx_cvol_new()` creates both `"<name> Switch"` and `"<name> Volume"` ALSA controls for each AC97 source/output register.
- Dependencies/integration:
  - Depends on `em28xx.h` state (`struct em28xx`, `adev`, refcounting, work items), USB core, ALSA PCM/control APIs, and AC97 helpers implemented in `em28xx-core.c`.
  - Only binds when `usb_audio_type == EM28XX_USB_AUDIO_VENDOR`; class-compliant USB audio is intentionally left to `snd-usb-audio`.
- Risks:
  - Concurrency is delicate: the IRQ path writes `hwptr_done_capture` under `snd_pcm_stream_lock_irqsave()`, while the pointer callback reads it under `adev.slock`; that mismatch is worth studying for race assumptions.
  - `capture_pcm_substream` is assigned on open and not cleared on close in this file; safe behavior depends on higher-level stream stop ordering and object lifetime elsewhere.
  - Multiple `FIXME`s are real limitations: period sizing is not fully dynamic, altsetting selection is partly heuristic, and sensor/media-graph integration is absent.
- Study notes: trace `struct em28xx_audio` fields in `em28xx.h`, then follow `em28xx_audio_analog_set()` in core code to understand why open/close toggle mute and AC97 state before streaming starts.
