# Research: sources/bpf-next/sound/isa/galaxy/Makefile

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/galaxy/Makefile`
- Build wiring for Aztech Galaxy ISA drivers.
- Produces two modules, `snd-azt1605.o` and `snd-azt2316.o`, each backed by a thin chip-specific wrapper plus shared `galaxy.c` inclusion.
- Integration role is simple Kbuild selection via `CONFIG_SND_AZT1605` / `CONFIG_SND_AZT2316`; there is no separate common object, so `galaxy.c` is compiled twice under different macro sets.
