# Research: sources/bpf-next/sound/isa/gus/interwave-stb.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/interwave-stb.c`
- Minimal STB variant wrapper for InterWave.
- Defines `SNDRV_STB` and includes `interwave.c`, enabling STB-specific code paths such as TEA6330T tone-control/I2C support and different PnP IDs/driver names.
- Integration role is compile-time specialization without duplicating the common InterWave implementation.
