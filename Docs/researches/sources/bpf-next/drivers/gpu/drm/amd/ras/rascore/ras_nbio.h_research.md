# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio.h`
Purpose: NBIO interface definitions. Important symbols: `struct ras_nbio_ip_func`, `struct ras_nbio`, `get_memory_partition_mode`; integration role is shared dispatch state for IRQ handling and NPS queries; study note: memory-partition mode is surfaced here because UMC address translation depends on it.
