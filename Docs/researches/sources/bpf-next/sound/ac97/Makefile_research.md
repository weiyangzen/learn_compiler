# Research: sources/bpf-next/sound/ac97/Makefile

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/ac97/Makefile`
Builds the new AC97 bus module `ac97.o` from `bus.o` and `codec.o`, with `snd_ac97_compat.o` added when `CONFIG_AC97_BUS_COMPAT` is on. Integration role is straightforward composition of the new bus core and optional compatibility layer.
