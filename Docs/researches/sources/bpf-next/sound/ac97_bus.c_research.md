# Research: sources/bpf-next/sound/ac97_bus.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/ac97_bus.c`
Legacy AC97 bus implementation. It provides the old `ac97_bus_type` and a standalone `snd_ac97_reset()` that reads vendor IDs directly through `snd_ac97_bus_ops`; integration role is compatibility for older drivers outside the new AC97 framework. Study note: unlike `sound/ac97/bus.c`, this file is minimal and does not model controllers/codecs as separate device objects.
