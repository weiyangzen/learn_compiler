# Research: sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-ctl.c

Source group: `group-003351-88a151c3b4ec`
Grouped report: `Docs/researches/groups/group-003351-88a151c3b4ec_research.md`

## `sources/bpf-next/drivers/staging/vc04_services/bcm2835-audio/bcm2835-ctl.c`
- Purpose: ALSA mixer/control implementation for volume, mute, destination, and HDMI IEC958 status.
- Important symbols/configuration: control ranges `CTRL_VOL_MAX`/`CTRL_VOL_MIN`; core handlers `snd_bcm2835_ctl_info/get/put`; SPDIF handlers `snd_bcm2835_spdif_*`; control arrays `snd_bcm2835_ctl` and `snd_bcm2835_spdif`; public registration helpers `snd_bcm2835_new_headphones_ctl`, `snd_bcm2835_new_hdmi_ctl`.
- Dependencies: ALSA control API, `bcm2835.h`, and transport-side `bcm2835_audio_set_ctls`.
- Integration role: bridges userspace mixer changes to per-stream firmware control updates by iterating `chip->alsa_stream[]`.
- Risks: `PCM_PLAYBACK_DEVICE` support exists in handlers but no visible control entry exposes it in `snd_bcm2835_ctl[]`; control update fan-out stops on first failing substream; control setters hold `audio_mutex` while calling into firmware update path, so latency/errors from transport happen under chip lock.
- Study notes: HDMI differs from headphones mainly by adding IEC958 controls on top of the shared volume/mute mixer.
