# Research: sources/bpf-next/sound/firewire/iso-resources.h

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/iso-resources.h`
- Purpose: Public header for the isochronous resource helper.
- Important symbols/configuration: `struct fw_iso_resources` tracks channel mask, owning unit, mutex, allocated channel/bandwidth, overhead, generation, and allocation state.
- Dependencies/integration: Included by multiple driver families and stream managers.
- Risks: Callers are expected to set `channels_mask` after `fw_iso_resources_init()` if hardware supports only a subset of channels.
- Study notes: Small header, but the `allocated`/`generation` fields explain many update/free conditionals in callers.
