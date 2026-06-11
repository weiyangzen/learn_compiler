# Research: sources/bpf-next/include/sound/mixer_oss.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/mixer_oss.h`
- OSS mixer compatibility structures, compiled only when mixer-OSS support is enabled.
- Important symbols: `snd_mixer_oss_slot`, `snd_mixer_oss`, `snd_mixer_oss_file`, and `snd_mixer_oss_ioctl_card`.
- Dependencies: ALSA card core and proc entry types.
- Integration role: maps ALSA mixer/control state into OSS mixer slots and recsrc semantics.
- Risks/study notes: this is compatibility infrastructure with driver-provided callbacks; masking and exclusive recsrc behavior are easy places for semantic drift.
