# Research: sources/bpf-next/sound/soc/ti/ams-delta.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/ti/ams-delta.c`
- Purpose: Full machine driver for the Amstrad E3/Delta phone, combining ASoC DAPM, GPIO mute control, a custom “Audio Mode” mixer control, and a TTY line discipline to steer a modem-controlled CX20442 codec.
- Important symbols: DAPM widgets/routes for handset vs speakerphone paths; `ams_delta_set_audio_mode()` / `ams_delta_get_audio_mode()` translate enum selections into pin states and AGC; hook-switch jack and GPIO setup; `cx81801_*` line-discipline callbacks use `v253_ops`, a timer, and `modem_codec` GPIO pulses to apply modem-side codec commands; `ams_delta_mute()` multiplexes digital mute over the same hardware path.
- Dependencies: GPIO, TTY line discipline API, ASoC jack/DAPM, OMAP McBSP, CX20442 codec header.
- Integration role: Single-card board driver with tightly board-specific behavior, including registering `N_V253` line discipline at runtime and mutating codec DAI ops if needed.
- Risks: heavy use of global statics makes this effectively single-instance; shares mute/config-pulse hardware and uses spinlocks/timers to avoid races; line-discipline behavior depends on modem responses ending with `'\r'`; mutates `codec_dai->driver->ops` at runtime if absent.
- Study notes: even without the line discipline, the card still registers and basic audio can work. Hook-switch DAPM linkage is only added after first modem response completes setup.
