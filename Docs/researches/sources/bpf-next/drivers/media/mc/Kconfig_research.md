# Research: sources/bpf-next/drivers/media/mc/Kconfig

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mc/Kconfig`
Single Kconfig entry enabling Media Controller support for DVB when `MEDIA_CONTROLLER` and `DVB_CORE` are set. Its role is purely configuration gating; risk is low, but the `EXPERIMENTAL` note signals API/behavior caution for DVB graph users. Study note: this file is an extension point, not implementation.
