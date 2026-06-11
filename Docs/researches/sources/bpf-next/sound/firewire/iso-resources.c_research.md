# Research: sources/bpf-next/sound/firewire/iso-resources.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/iso-resources.c`
- Purpose: Shared helper for allocating, updating, and freeing FireWire isochronous channel/bandwidth resources.
- Important symbols/configuration: `fw_iso_resources_allocate()` computes packet bandwidth from payload size and speed, adds bus-topology-derived overhead, waits up to one second after bus reset, then calls `fw_iso_resource_manage()`. `fw_iso_resources_update()` reclaims the same channel after reset.
- Dependencies/integration: Used broadly by Digi, Fireface, iSight, and likely MOTU/other drivers. Depends on FireWire core `fw_iso_resource_manage()` and card generation/gap count.
- Risks: Allocation/update are interruptible and bus-reset-sensitive; callers must handle `-ERESTARTSYS`, `-EAGAIN`, or resource exhaustion. Deallocation logs errors but otherwise cannot force recovery.
- Study notes: This helper abstracts a common pain point in FireWire audio drivers; understanding `generation` and `bandwidth_overhead` here helps explain bus-reset handling elsewhere.
