# Research: sources/bpf-next/sound/core/seq/seq.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/seq.c`
- Purpose: top-level ALSA sequencer module init/exit and global module parameters.
- Important symbols/config: `seq_client_load[]` autoload list, default timer module parameters (`seq_default_timer_*`), `alsa_seq_init/exit`.
- Dependencies/integration: initializes client manager, sequencer character device, proc info, internal system client, and autoload support; teardown reverses those plus queue deletion.
- Risks: initialization is staged; failures after partial setup rely on the ordered unwind labels being correct. Default timer device changes with `CONFIG_SND_SEQ_HRTIMER_DEFAULT`.
- Study notes: this file is orchestration only; the functional ABI lives mostly in `seq_clientmgr.c`.
