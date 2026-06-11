# Research: sources/bpf-next/sound/usb/media.h

Source group: `group-004405-64fbae875ad1`
Grouped report: `Docs/researches/groups/group-004405-64fbae875ad1_research.md`

## `sources/bpf-next/sound/usb/media.h`
- **Purpose:** Public declarations and config gating for the USB-audio Media Controller integration.
- **Important symbols/configuration:** `struct media_ctl` describes a per-stream media entity plus interface link and pipeline; `struct media_mixer_ctl` describes a mixer entity with `MEDIA_MIXER_PAD_MAX` pads. Under `CONFIG_SND_USB_AUDIO_USE_MEDIA_CONTROLLER`, the full API is exposed; otherwise inline no-op stubs are compiled.
- **Dependencies:** Media core headers and ALSA core types when enabled; only forward API signatures when disabled.
- **Integration role:** Lets the main USB-audio code call media hooks unconditionally without scattered `#ifdef`s.
- **Risks:** With the config disabled, callers silently get no-op behavior, so feature expectations must be tied to Kconfig rather than runtime probing.
- **Study notes:** `MEDIA_MIXER_PAD_MAX` is derived from `SNDRV_PCM_STREAM_LAST + 2`, matching one sink plus one source pad per ALSA stream direction.
