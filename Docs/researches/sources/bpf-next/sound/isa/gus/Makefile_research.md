# Research: sources/bpf-next/sound/isa/gus/Makefile

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/Makefile`
- Kbuild for the Gravis UltraSound family.
- Defines shared library object `snd-gus-lib.o` from the core GF1/InterWave support files, then links board-specific frontends (`gusclassic`, `gusextreme`, `gusmax`, `interwave`, `interwave-stb`) against it.
- Integration role: exposes a reusable internal library within ALSA ISA GUS drivers; `interwave-stb` is a thin variant of `interwave.c`.
