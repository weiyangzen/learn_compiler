# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_timer.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_timer.c`
- Purpose: emulates OSS timer semantics on top of ALSA sequencer queues.
- Important symbols: `snd_seq_oss_timer_new/delete`, `snd_seq_oss_process_timer_event`, tempo conversion `calc_alsa_tempo`, queue-control helpers `snd_seq_oss_timer_start/stop/continue/tempo/ioctl`.
- Dependencies/integration: sends queue-control events to ALSA system timer port and uses per-open queue IDs from `seq_oss_devinfo`.
- Risks: only a subset of OSS timer commands is implemented; unsupported ioctls silently succeed. Timer state is mutable without explicit locking, assuming serialization at higher levels.
- Study notes: `TMR_WAIT_REL`, `TMR_WAIT_ABS`, and legacy `SEQ_WAIT` mutate `cur_tick` locally before later events are enqueued.
