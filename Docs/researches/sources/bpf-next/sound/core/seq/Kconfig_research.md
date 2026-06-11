# Research: sources/bpf-next/sound/core/seq/Kconfig

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/Kconfig`
- Purpose: Kconfig surface for ALSA sequencer, OSS sequencer emulation, and UMP-related options.
- Important configuration: `SND_SEQUENCER` selects `SND_TIMER` and `SND_SEQ_DEVICE`; `SND_SEQUENCER_OSS` depends on `SND_OSSEMUL`; `SND_SEQ_MIDI` defaults from `SND_RAWMIDI`; `SND_SEQ_UMP` defaults from `SND_UMP`; `SND_SEQ_UMP_CLIENT` requires both `SND_UMP` and `SND_SEQ_UMP`.
- Integration role: controls which objects are built in the companion Makefiles and gates code paths in `rawmidi.c`, `seq.c`, and OSS emulation.
- Risks: enabling sequencer OSS emulation pulls legacy interfaces that widen ABI surface; UMP enablement implicitly changes conversion paths for MIDI 2.0 capable clients.
- Study notes: `SND_SEQ_HRTIMER_DEFAULT` chooses the sequencer’s default timer backend, not just a build dependency.
