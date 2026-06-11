# Research: sources/bpf-next/include/sound/seq_oss.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/seq_oss.h`
- Purpose: OSS-sequencer compatibility interface.
- Important symbols/config: `struct snd_seq_oss_arg` carries open context, port address, mode, and event-passing policy; `struct snd_seq_oss_callback` exposes open/close/ioctl/load_patch/reset/raw_event hooks; flags define file modes, sequencer modes, event-passing behavior, default control rate, and max queue length; `struct snd_seq_oss_reg` packages registration data.
- Dependencies/integration/risk: bridges legacy OSS semantics onto ALSA sequencer infrastructure. Risk is mostly behavioral compatibility: callbacks must understand old OSS notions such as patch loading and raw event delivery, which differ from native ALSA models.
