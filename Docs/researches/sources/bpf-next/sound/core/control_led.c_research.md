# Research: sources/bpf-next/sound/core/control_led.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/control_led.c`
- Purpose: maps selected ALSA controls to LED triggers and exposes runtime attachment/mode control through sysfs.
- Important symbols: `struct snd_ctl_led`, `struct snd_ctl_led_card`, `struct snd_ctl_led_ctl`; modes `MODE_FOLLOW_MUTE`, `MODE_FOLLOW_ROUTE`, `MODE_OFF`, `MODE_ON`; static LED set currently covers `speaker` and `mic`.
- Integration: registers a control-layer listener via `snd_ctl_register_layer()`, consumes control notifications (`ADD`, `INFO`, `VALUE`, `REMOVE`), and drives `led_trigger_event()` on `audio-mute` / `audio-micmute`.
- Sysfs surface: per-LED `mode` and `brightness`; per-card attach/detach/reset/list interfaces. `set_led_id()` parses text control identifiers like `numid=`, `iface=`, `name=`, `index=`.
- Concurrency/risk: global state is protected by `snd_ctl_led_mutex`; control lookup/update also touches `card->controls_rwsem`. `mode_store()` silently accepts unrecognized strings by returning `count` without changing mode.
- Study notes: routing state is aggregated across all tracked controls in a group; `snd_ctl_led_set_state()` can lazily add a control into the tracked list the first time it sees a matching notification.
