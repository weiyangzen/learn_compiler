# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_timer.h

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_timer.h`
- Purpose: timer state definition and API for OSS timer emulation.
- Important symbols: `struct seq_oss_timer` fields (`cur_tick`, `realtime`, `running`, ALSA `tempo/ppq`, OSS `oss_tempo/oss_timebase`) and inline `snd_seq_oss_timer_cur_tick()`.
- Integration role: used by RW, event conversion, ioctl, and write-sync code.
- Risks: no internal locking is declared here; callers rely on external serialization.
- Study notes: `snd_seq_oss_timer_reset` is just an alias to `snd_seq_oss_timer_start`.
