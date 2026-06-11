# Research: sources/bpf-next/drivers/ps3/ps3av.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ps3/ps3av.c`
Purpose: core PS3 AV backend driver that probes the PS3 AV settings vuart device, tracks hardware ports/modes, and exports higher-level video/audio mode APIs used by other PS3 code.

Important symbols/configuration: global `ps3av` singleton holds device state, `video_mode_table[]` maps logical mode IDs to wire format/aspect/resolution, `cmd_table[]` whitelists supported CIDs, `timeout` module param controls vuart polling, `safe_mode` forces conservative HDMI auto-mode selection.

Dependencies: relies on `asm/ps3av.h` packet/layout constants, low-level vuart helpers from `vuart.h`, and command helpers implemented in `ps3av_cmd.c`; uses workqueues/completions/mutexes for serialized command I/O and deferred video-mode switching.

Integration role: owns the command transport (`ps3av_do_pkt()`), startup/shutdown registration (`ps3_vuart_port_driver`), monitor probing, region-based fallback mode selection, and exported symbols like `ps3av_set_video_mode()`, `ps3av_set_audio_mode()`, and mute helpers.

Risks: singleton/global state prevents multi-device support; many paths collapse errors to `-1`, losing diagnostics; mode changes depend on sleeps/workqueue timing; `ps3av_set_audio_mode()` iterates `num_of_audio` but indexes `ps3av->av_port[i]`, which mixes AV/SPDIF accounting and is worth checking against port-array sizing/intent.

Study notes: read `ps3av_do_pkt()` and `ps3av_auto_videomode()` first; they explain transport and policy. The monitor quirk table and `ps3av_resbit2id()` encode practical compatibility behavior.
