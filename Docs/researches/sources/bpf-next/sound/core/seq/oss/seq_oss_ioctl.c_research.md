# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_ioctl.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_ioctl.c`
- Purpose: OSS ioctl dispatcher layered over ALSA sequencer helpers.
- Important symbols: info-copy helpers for synth/MIDI metadata, out-of-band event sender `snd_seq_oss_oob_user()`, and main `snd_seq_oss_ioctl()`.
- Dependencies/integration: delegates timer commands to `snd_seq_oss_timer_ioctl`, synth-specific commands to `snd_seq_oss_synth_ioctl`, queue queries to readq/writeq helpers, and event injection to `snd_seq_oss_process_event`.
- Risks: `SNDCTL_SEQ_PANIC` performs reset but returns `-EINVAL`, which may surprise callers expecting success. Default case forwards arbitrary write-side ioctls to synth `0`, so behavior depends heavily on low-level synth drivers.
- Study notes: `SNDCTL_SEQ_SYNC` loops on `snd_seq_oss_writeq_sync()` until completion or signal, matching legacy “drain/sync” semantics.
