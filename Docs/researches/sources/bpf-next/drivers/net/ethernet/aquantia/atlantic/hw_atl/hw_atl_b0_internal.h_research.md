# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0_internal.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_b0_internal.h`
- Purpose: B0-specific constants for descriptor fields, queue limits, LRO/RSS layout, PTP buffer reservations, interrupt moderation bounds, and hardware register-related values.
- Important symbols/config: enlarged MTU, `HW_ATL_B0_TC_MAX 8`, VLAN/LRO/RSS masks, PTP buffer sizes, RXD status field definitions, interrupt moderation min/max, rate-control-related constants, expected FW version.
- Dependencies/integration: directly shapes B0 descriptor encoding/decoding and capability logic in `hw_atl_b0.c`.
- Risks/study notes: this is the reference for interpreting B0 RX/TX descriptor fields and packet-type bits; comparing these definitions with A0 explains why generic ring code can stay mostly shared while backend receive/transmit parsing diverges.
