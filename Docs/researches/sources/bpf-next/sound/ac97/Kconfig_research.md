# Research: sources/bpf-next/sound/ac97/Kconfig

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/ac97/Kconfig`
Defines the newer AC97 bus framework knobs: `AC97_BUS_NEW` and optional `AC97_BUS_COMPAT`. Purpose is to separate the new AC97 controller/codec bus model from the legacy `AC97_BUS`; study note: compat support is only allowed when the new bus is enabled and the legacy bus is not.
