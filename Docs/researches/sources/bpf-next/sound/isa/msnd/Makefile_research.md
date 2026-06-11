# Research: sources/bpf-next/sound/isa/msnd/Makefile

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/msnd/Makefile`
- Kbuild manifest for the Turtle Beach MultiSound drivers.
- Builds shared `snd-msnd-lib.o` from `msnd.o` and `msnd_pinnacle_mixer.o`, then links `snd-msnd-pinnacle.o` or `snd-msnd-classic.o` based on config.
- Integration role mirrors the GUS layout: a shared library object plus small board-specific modules selected by `CONFIG_SND_MSND_PINNACLE` / `CONFIG_SND_MSND_CLASSIC`.
