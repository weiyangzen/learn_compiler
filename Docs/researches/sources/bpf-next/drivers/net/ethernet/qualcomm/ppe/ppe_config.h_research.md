# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_config.h

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_config.h`
Purpose: exported PPE configuration API and shared enums/structs for scheduler, resource allocation, service-code bypass maps, action types, RSS config, and queue mapping. Important symbols are `struct ppe_scheduler_cfg`, `enum ppe_resource_type`, `struct ppe_queue_ucast_dest`, the bypass enums sizing the bitmaps, `struct ppe_sc_cfg`, and `struct ppe_rss_hash_cfg`. Integration role: this is the callable interface used by `ppe_config.c` internally and potentially by future PPE-adjacent code. Study notes: constants like queue table bases and bitmap sizes are part of the driver’s software ABI against hardware tables.
