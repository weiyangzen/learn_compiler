# Research: sources/bpf-next/sound/virtio/virtio_pcm_ops.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/virtio/virtio_pcm_ops.c`
- Purpose: ALSA PCM operation callbacks for virtio-snd playback/capture streams.
- Important symbols/configuration: reverse format/rate maps `g_a2v_format_map`/`g_a2v_rate_map`; callbacks `virtsnd_pcm_open`, `hw_params`, `prepare`, `trigger`, `sync_stop`, pointer/ack helpers; exported `virtsnd_pcm_ops[]`.
- Dependencies: ALSA substream lifecycle, indirect PCM transfer helpers, virtio control-message path, transport functions from `virtio_pcm_msg.c`.
- Integration role: negotiates device params (`SET_PARAMS`), allocates/free period messages, transitions backend state via `PREPARE/START/STOP/RELEASE`, and bridges ALSA indirect-copy flow into `virtsnd_pcm_msg_send()`.
- Risks: `trigger(START)` sets `xfer_enabled` before sending the `START` control message; if the control send fails, state may temporarily diverge until later recovery. `sync_stop()` treats queue drain as the release-complete signal and can time out, leaving message memory intentionally retained.
- Study notes: the file-level comment on message lifetime is important; it explains why `hw_free()` is deliberately conservative.
