# Research: sources/bpf-next/include/uapi/linux/dvb/audio.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dvb/audio.h`
- Deprecated DVB audio-decoder ioctl API: enums for source, play state, and channel selection; `audio_mixer_t` and `audio_status_t`; capability bits like `AUDIO_CAP_AC3`; and classic ioctls such as `AUDIO_PLAY`, `AUDIO_GET_STATUS`, `AUDIO_SET_MIXER`.
- Integration is legacy MPEG-TS decoder control, not modern media APIs; the main risk is relying on deprecated semantics and sparse typing on many `_IO('o', n)` commands that imply out-of-band argument conventions.
