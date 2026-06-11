# Research: sources/bpf-next/sound/drivers/dummy.c

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/drivers/dummy.c`
Purpose: Dummy ALSA soundcard driver for testing, exposing configurable PCM devices, a synthetic mixer, optional fake DMA buffers, and timer-backed period progression.

Important symbols/configuration:
- Module params: `index`, `id`, `enable`, `model`, `pcm_devs`, `pcm_substreams`, `mixer_volume_level_min/max`, `fake_buffer`, optional `hrtimer`.
- Models: `model_emu10k1`, `model_rme9652`, `model_ice1712`, `model_uda1341`, `model_ac97`, `model_ca0106`.
- Timer abstraction: `dummy_timer_ops` with system-timer backend and optional hrtimer backend.
- PCM ops: `dummy_pcm_open/close`, `dummy_pcm_prepare`, `dummy_pcm_trigger`, `dummy_pcm_pointer`, optional fake-buffer `copy/fill_silence/page`.
- Mixer controls: volume and capture-switch controls, plus `External I/O Box` toggling CD control active state.
- Optional proc debug interface under `CONFIG_SND_DEBUG && CONFIG_SND_PROC_FS`.

Dependencies/integration:
- Depends on ALSA PCM/control/rawmidi/info core, Linux timer/hrtimer/platform-device support.
- Built as a generic testing driver from the `sound/drivers` menu.

Integration role:
- Provides a no-hardware ALSA endpoint for exercising PCM and mixer paths, with several hardware-shape presets and timer choices.

Risks:
- `fake_buffer` mode bypasses real backing storage and relies on stub copy/silence/page behavior; useful for testing but unlike hardware-backed flows.
- The capture-switch change calculation in `snd_dummy_capsrc_put()` uses `&&` rather than `||`, so single-channel changes may not report a change bit.
- Hrtimer stop path avoids cancel when callback is running; behavior depends on callback/trigger interplay.

Study notes:
- Separate “driver personality” concerns (model constraints, mixer controls) from “time progression” concerns (systimer vs hrtimer).
- The proc writer can mutate `snd_pcm_hardware` fields live in debug builds, which is notable for testing behavior.
