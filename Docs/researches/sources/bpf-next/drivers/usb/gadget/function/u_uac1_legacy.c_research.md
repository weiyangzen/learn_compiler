# Research: sources/bpf-next/drivers/usb/gadget/function/u_uac1_legacy.c

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/u_uac1_legacy.c`
- Purpose: legacy UAC1 helper that connects gadget audio streaming to existing ALSA device files in `/dev/snd/*` instead of creating a virtual ALSA gadget card.
- Key symbols: helper parameter refiners `snd_interval_refine_set()` and `_snd_pcm_hw_param_set()`; `playback_default_hw_params()` hardwires playback to interleaved 16-bit stereo 48 kHz; `u_audio_playback()` writes USB-received audio into the playback PCM substream; `gaudio_open_snd_dev()/gaudio_close_snd_dev()` open and close control/playback/capture files; `gaudio_setup()/gaudio_cleanup()` are exported lifecycle wrappers.
- Dependencies: ALSA kernel PCM ioctls/write path, VFS file operations, `u_uac1_legacy.h`.
- Integration role: legacy gadget code can forward USB audio into an already-existing ALSA card/device rather than using the newer `u_audio.c` virtual sound-card model.
- Risks: playback parameters are effectively fixed to 48 kHz stereo S16LE in the visible setup path. `u_audio_playback()` retries on short/error writes with `goto try_again`, which could spin if the underlying PCM repeatedly fails. Error cleanup in `gaudio_open_snd_dev()` is partial and depends on later caller cleanup.
- Study notes: this path is structurally very different from `u_audio.c`: it treats ALSA as an external sink/source reached through file handles and kernel ioctls, not as an in-kernel PCM device it owns.
