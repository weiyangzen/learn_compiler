# Research: sources/bpf-next/drivers/usb/gadget/function/f_uac1_legacy.c

Source group: `group-003418-221a57338000`
Grouped report: `Docs/researches/groups/group-003418-221a57338000_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_uac1_legacy.c`
- Purpose: older UAC1 gadget implementation using `gaudio` and a simpler playback-only style data path rather than the newer `g_audio` helper stack.
- Important symbols/configuration: `struct f_audio`, `struct f_audio_buf`, static AC/AS descriptors, `feature_unit` plus `mute_control`/`volume_control`, configfs knobs for `req_buf_size`, `req_count`, `audio_buf_size`, and device-node names `fn_play`/`fn_cap`/`fn_cntl`.
- Dependencies: `u_uac1_legacy.h` and legacy `gaudio_*`/`u_audio_playback()` helpers; queues isoch OUT data into an internal `play_queue`, drained by `f_audio_playback_work()`.
- Integration role: `f_audio_set_alt()` allocates/queues OUT requests when streaming starts, control requests are routed through selector/control lists, and `gaudio_setup()` is performed once per options instance via `bound`.
- Risks: control state is generic memory-backed state only (`generic_set_cmd()`/`generic_get_cmd()`), not obviously synchronized with the audio engine; `f_audio_disable()` is empty; the string configfs store macro appears buggy (`if (tmp) { ret = -ENOMEM; ... }`), which rejects successful allocations and leaves failed allocations untreated.
- Study notes: only one discrete sampling rate is advertised; descriptor content is mostly static and much less configurable than `f_uac1.c`; the playback path batches USB payloads into larger buffers before calling `u_audio_playback()`.
