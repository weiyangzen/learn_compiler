# Research: sources/bpf-next/sound/core/oss/mixer_oss.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/oss/mixer_oss.c`
- Purpose: large OSS mixer emulation layer that exposes `/dev/mixer` semantics over ALSA controls and supports runtime proc-based remapping.
- Important symbols: file ops `snd_mixer_oss_f_ops`, ioctl core `snd_mixer_oss_ioctl1()`, dynamic control mapping structures `struct snd_mixer_oss`, `struct snd_mixer_oss_slot`, internal `struct slot`, build helpers `snd_mixer_oss_build_*()`, notify hook `snd_mixer_oss_notify_handler()`.
- Integration: opens through OSS minor lookup, tracks files via `snd_card_file_add()`, installs/uninstalls through the global `snd_mixer_oss_notify_callback`, and optionally publishes `/proc/asound/cardX/oss_mixer`.
- Key behavior: translates OSS ioctls for info/devmask/stereo/recmask/caps/recsrc/volume, converts 0..100 OSS levels to ALSA integer ranges, and maps logical OSS mixer channels onto ALSA control names like `"PCM Playback Volume"` or `"Capture Source"`.
- Risks: mapping is heuristic and name-based; runtime proc remapping can override defaults. Control accesses run under `controls_rwsem` and bail out on `card->shutdown`, so disappearance during hot-unplug is expected.
- Study notes: capture-source handling supports both exclusive enumerated `"Capture Source"` controls and per-channel capture switch/route controls.
