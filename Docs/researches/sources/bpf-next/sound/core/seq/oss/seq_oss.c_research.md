# Research: sources/bpf-next/sound/core/seq/oss/seq_oss.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss.c`
- Purpose: module entry, OSS minor registration, file operations, and `/proc` exposure for the OSS-compatible sequencer.
- Important symbols: `seq_oss_synth_driver` for sequencer-device synth driver registration; file ops `odev_*`; `register_device()/unregister_device()` for OSS minors; optional proc hooks `register_proc()/unregister_proc()`.
- Dependencies/integration: wraps `snd_seq_oss_open/read/write/ioctl/poll/release`; registers `SNDRV_OSS_DEVICE_TYPE_SEQUENCER` and `SNDRV_OSS_DEVICE_TYPE_MUSIC`; creates an ALSA sequencer client via `snd_seq_oss_create_client()`.
- Risks: global `register_mutex` serializes open/release/ioctl paths, which simplifies teardown but can become a bottleneck. `SNDCTL_SEQ_SYNC` intentionally skips interruptible locking to avoid deadlock patterns.
- Study notes: `/dev/music` maps to “music mode” and `/dev/sequencer` to “synth mode”; compat ioctl is a simple pointer-width wrapper.
