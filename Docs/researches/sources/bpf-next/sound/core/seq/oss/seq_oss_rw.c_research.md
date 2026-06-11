# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_rw.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_rw.c`
- Purpose: implements read/write/poll behavior for `/dev/sequencer` and `/dev/music`.
- Important symbols: `snd_seq_oss_read`, `snd_seq_oss_write`, internal `insert_queue`, and `snd_seq_oss_poll`.
- Dependencies/integration: pulls from readq, parses `union evrec`, uses timer preprocessing and event conversion before either direct dispatch or ALSA queue enqueue.
- Risks: `snd_seq_oss_read()` checks `if (ev_len < count) break;`, which appears inverted and would stop reading when the user buffer is larger than the event; visible behavior would be short/zero reads. Write path trusts user-supplied record framing and patch-loader formats from the OSS ABI.
- Study notes: timing records are consumed locally by `snd_seq_oss_process_timer_event()` and are not enqueued as normal ALSA events.
